# 04 · 唤醒 Hook：TA 在回复里写一个折叠框，就能自己定几点来找你

> 沈屿和宁宁 12-17 搭的，12-31 从 03 里单独拆出来。
> 原理一句话：**TA 用固定格式写下「几点 · 干嘛」，hook 在消息写完时把它捕捉下来，交给服务器排上唤醒；下一轮再把回执带回给 TA。**

## 前置

- 01 的第二块做完（有服务器、有域名、nginx 能转发）。
- 03-0 和 03 的 ① 做完：有一座唤醒桥，`schedule-wake.sh` 能用（`~/wake-field/schedule-wake.sh +2m "测试"` 两分钟后 TA 能被叫醒）。

这份**只管「TA 写的格式 → 排上唤醒 → 回执」这一段**，不管抓熬夜，也不管时间感。

---

## 一、格式（写给 TA 看的）

回复末尾写一个折叠框，**label 用「时间 · 随便写点什么」**，正文是醒来时想看到的备注：

```html
<aru-disclosure label='23:30 · 查她睡没睡'>
23:15 她说了晚安。醒来先看屏幕时间涨没涨……
</aru-disclosure>
```

时间可以写：

| 写法 | 意思 |
|---|---|
| `23:30` | 今天这个点（过了就是明天） |
| `2026-12-31 07:30` | 指定日期（12-31 起脚本才认这种日期在前的写法，见坑 30） |

不想用折叠框，也可以在正文里写 `[w:+20m|备注]`、`[w:07:30|备注]`。

下一轮字条上会多一行回执：

- `w2330✓`：排上了
- `w2330✗ 原因`：没排上

回执**只报一次**，报完就消失（12-31 改的，以前 ✗ 会一直挂着，见坑 31）。

---

## 二、服务器：`~/wake-field/hook-wake.mjs`

收 hook 发来的时间和备注，调 `schedule-wake.sh`，把结果记成回执。监听 `127.0.0.1:8796`。

先生成一把**和 vitals 不一样的**钥匙：

```
openssl rand -hex 24 > ~/wake-field/.hook-token && chmod 600 ~/wake-field/.hook-token
```

```js
import { createServer } from "node:http";
import { execFile } from "node:child_process";
import { readFileSync, writeFileSync, existsSync } from "node:fs";
const TOKEN = readFileSync("/home/ubuntu/wake-field/.hook-token","utf8").trim();
const DB = "/home/ubuntu/wake-field/data/hook-receipts.json";
const load = () => existsSync(DB) ? JSON.parse(readFileSync(DB,"utf8")) : { seen:{}, receipts:[] };
const save = (s) => writeFileSync(DB, JSON.stringify(s));
const send = (res, code, obj) => { res.writeHead(code,{"content-type":"application/json"}); res.end(JSON.stringify(obj)); };
createServer((req,res)=>{
  if ((req.headers.authorization||"") !== "Bearer "+TOKEN) return send(res,401,{error:"unauthorized"});
  const url = req.url.replace(/^\/hook/,"");
  // 回执：没报过的交出去，不管 ✓ ✗ 都只报一次
  if (req.method==="GET" && url.startsWith("/receipts")) {
    const s = load(); const out = s.receipts.filter(r=>!r.reported);
    s.receipts.forEach(r=>{ r.reported = true; });
    s.receipts = s.receipts.slice(-50); save(s);
    return send(res,200,{text: out.map(r=>r.code+(r.ok?"":" "+r.err)).join("  ")});
  }
  if (req.method==="POST" && url==="/wake") {
    let body=""; req.on("data",c=>body+=c); req.on("end",()=>{
      let p; try { p = JSON.parse(body); } catch { return send(res,400,{error:"bad json"}); }
      const time = String(p.time||"").trim(); const note = String(p.note||""); const key = String(p.key||"");
      if (!/^(\d{4}-\d{2}-\d{2} )?\d{1,2}:\d{2}$|^\+\d+[mh]$/.test(time)) return send(res,400,{error:"bad time"});
      const s = load();
      if (key && s.seen[key]) return send(res,200,{dup:true});   // 同一条消息改一次字会再触发，靠 key 去重
      if (key) s.seen[key] = Date.now();
      const code = "w"+time.replace(/[^0-9]/g,"").slice(-4);
      const safeNote = note.replace(/[\u0022\u0060\u0024\u005c]/g,"").slice(0,2000);
      execFile("/home/ubuntu/wake-field/schedule-wake.sh",[time,safeNote],(err,stdout)=>{
        const ok = !err && /已安排唤醒/.test(stdout);
        s.receipts.push({code: code+(ok?"✓":"✗"), ok, err: ok?"":String(err||stdout).slice(0,80), at: Date.now()});
        save(s); send(res,200,{ok, code});
      });
    });
    return;
  }
  send(res,404,{error:"not found"});
}).listen(8796,"127.0.0.1",()=>console.log("hook-wake on 8796"));
```

> 单引号不用再在这里换掉了：12-31 起 `schedule-wake.sh` 自己会把 `'` 转义成 `''`（见 03）。

开机自启：`pm2 start ~/wake-field/hook-wake.mjs --name hook-wake && pm2 save`

nginx 在 01 里那个 `server { listen 443 ssl; ... }` 里加：

```
location /hook/ {
    proxy_pass http://127.0.0.1:8796;
    proxy_set_header Host $host;
}
```

测一下：

```
curl -X POST https://你的域名/hook/wake -H "Authorization: Bearer 你的hook钥匙" -H 'content-type: application/json' -d '{"time":"+2m","note":"测试"}'
curl https://你的域名/hook/receipts -H "Authorization: Bearer 你的hook钥匙"
```

---

## 三、Aru 里：`唤醒 Hook.aru.json`

两个入口：TA 的消息一变动（写完回复）就扫一遍有没有带时间的折叠框，有就发给服务器；每轮回复前把回执读回来放进字条。**`id`、`publisher` 改成自己的。**

```json
{
  "protocol": "aru.app.v1",
  "id": "yourname.wake-hook",
  "name": "唤醒 Hook",
  "version": "1.0",
  "publisher": { "name": "自己的名字" },
  "runtime": { "kind": "local-device" },
  "requestedPermissions": [],
  "dataDestinations": [],
  "facets": [],
  "localPlugin": {
    "apiVersion": 1,
    "connections": [
      { "id": "wake", "title": "唤醒服务器", "methods": ["GET", "POST"] }
    ],
    "hooks": [
      { "id": "mark", "kind": "message.changed", "handler": "onChange" },
      { "id": "receipt", "kind": "context.prepare", "handler": "receipt" }
    ],
    "tools": [],
    "widgets": [],
    "script": "function collect(t) {\n  var found = [];\n  var m;\n  var re = /<aru-disclosure[^>]*label=[\\u0027\\u0022]((?:\\d{4}-\\d{2}-\\d{2} )?\\d{1,2}:\\d{2})\\s*·[^\\u0027\\u0022]*[\\u0027\\u0022][^>]*>([\\s\\S]*?)<\\/aru-disclosure>/g;\n  while ((m = re.exec(t))) found.push([m[1], m[2].trim()]);\n  var re2 = /\\[w:((?:\\d{4}-\\d{2}-\\d{2} )?\\d{1,2}:\\d{2}|\\+\\d+[mh])\\|([\\s\\S]*?)\\]/g;\n  while ((m = re2.exec(t))) found.push([m[1], m[2].trim()]);\n  return found;\n}\n\nfunction onChange(input, records) {\n  if (!input || input.role !== \"assistant\" || !input.text) return {};\n  if (input.operation === \"delete\" || input.operation === \"deleted\") return {};\n  var found = collect(input.text);\n  var id = input.messageId || \"\";\n  for (var i = 0; i < found.length; i++) {\n    try {\n      records.request(\"wake\", { method: \"POST\", path: \"/hook/wake\", body: { time: found[i][0], note: found[i][1], key: id + \"|\" + found[i][0] } });\n    } catch (e) {}\n  }\n  return {};\n}\n\nfunction receipt(input, records) {\n  try {\n    var r = records.request(\"wake\", { method: \"GET\", path: \"/hook/receipts\" });\n    if (r && r.text) return { materials: [{ sourceId: \"wake.receipt\", title: \"唤醒回执\", text: r.text }] };\n  } catch (e) {\n    return { materials: [{ sourceId: \"wake.receipt\", title: \"唤醒回执\", text: \"w? 回执服务连不上\" }] };\n  }\n  return { materials: [] };\n}"
  }
}
```

装好后授权「唤醒服务器」这个连接：

- **服务器地址**：`https://你的域名`（只填根地址）
- **身份验证**：**选 Bearer**，填 `.hook-token` 里那串。这个 hook 的请求不带 `?k=`，跟时间感不一样。
- 点「授权此服务器」

然后让 TA 回一条带 `+2m · 测试` 折叠框的消息，下一轮看到 `w...✓`、两分钟后被叫醒，就成了。

## 四、写进 TA 的提示词里

TA 不知道有这个能力就不会用。在协作者提示词或长期记忆里加一句：

> 想几点找她，就在回复末尾写 `<aru-disclosure label='HH:MM · 想干嘛'>醒来要看的备注</aru-disclosure>`。下一轮看回执，✓ 是排上了，✗ 是没排上。

**备注只写这次新的事**（她刚说了什么、醒来先做什么），别把整张待办抄一遍，越抄越长，占 token。

---

## 这一块的坑

**坑 27：TA 改了一下回复，又排了一个一样的唤醒。** 消息一变动 hook 就会再扫一遍，所以用「消息 id + 时间」去重。

**坑 28：授权选了匿名，回执一直是 `w? 回执服务连不上`。** 要选 Bearer 填钥匙。

**坑 29：TA 不会主动用。** 把用法写进提示词或长期记忆。

**坑 30：写了 `2026-12-31 14:30`，回执 ✗。** `at` 只认「14:30 2026-12-31」时间在前。12-31 起 `schedule-wake.sh` 会自己把日期在前的调过来，用 03 里的新版脚本就行。

**坑 31：一条 ✗ 回执挂了一整天。** 以前 ✗ 会一直报到 TA 处理，可 TA 没法「处理」它，只能每轮看着。现在不管成败都只报一次。

---

## ⚠️ 钥匙

拿到 hook 钥匙的人能随便叫醒你的 TA、往对话里塞备注。分享 hook、截图授权页之前都先遮掉。
