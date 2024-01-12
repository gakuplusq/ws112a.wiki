## 複製同學的內容 看懂了並無修改
* CODE
```js
import { Application, Router, send } from "https://deno.land/x/oak/mod.ts";
 
const peoples = new Map();
peoples.set("sawa", {
  name: "sawa",
  tel: "09-02308220",
});
peoples.set("yuu", {
  name: "myuu",
  tel: "09-55600192",
});

const router = new Router();
router
  .get("/", (ctx) => {
    ctx.response.body = ctx.response.redirect("http://127.0.0.1:8000/public/");
  })
  .get("/people", (ctx) => {
    ctx.response.body = Array.from(peoples.values());
  })
  .post("/people/add", async (ctx) => {
    const body = ctx.request.body()
    if (body.type === "form") {
      const pairs = await body.value
      console.log('pairs=', pairs)
      const params = {}
      for (const [key, value] of pairs) {
        params[key] = value
      }
      console.log('params=', params)
      let name = params['name']
      let tel = params['tel']
      console.log(`name=${name} tel=${tel}`)
      if (peoples.get(name)) {
        ctx.response.type = 'text/html'
        ctx.response.body = `<p>acc exist already</p><p><a href="http://127.0.0.1:8000/public/hw4(add).html">regist</a></p>`
      } else {
        peoples.set(name, {name, tel})
        ctx.response.type = 'text/html'
        ctx.response.body = `<p>success</p><p><a href="http://127.0.0.1:8000/public/hw4(find).html">login</a></p>`
      }
  
    }

  })
  .post("/people/find", async (ctx) => {
    const body = ctx.request.body()
    if (body.type === "form") {
      const pairs = await body.value
      console.log('pairs=', pairs)
      const params = {}
      for (const [key, value] of pairs) {
        params[key] = value
      }
      console.log('params=', params)
      let name = params['name']
      let tel = params['tel']
      console.log(`name=${name} tel=${tel}`)
      if (peoples.get(name)&&tel==peoples.get(name).tel) {
        ctx.response.type = 'text/html'
        ctx.response.body = "login success"
      } else {
        peoples.set(name, {name, tel})
        ctx.response.type = 'text/html'
        ctx.response.body = `<p>fail</p><p><a href="http://127.0.0.1:8000/public/hw4(find).html">login again</a></p>`
      }
  
    }
  })
  .get("/public/(.*)", async (ctx) => {
    let wpath = ctx.params[0]
    console.log('wpath=', wpath)
    await send(ctx, wpath, {
      root: Deno.cwd()+"/",
      index: "hw4(index).html",
    })
  })

const app = new Application();

app.use(router.routes());
app.use(router.allowedMethods());

console.log('start at : http://127.0.0.1:8000')

await app.listen({ port: 8000 });
```
* ADD
```js
<form action="/people/add" method="post">
    <input type="text" name="name" placeholder="name"/>
    <input type="text" name="tel" placeholder="tel"/>
    <input type="submit" value="Add">
</form>
```
* FIND
```js
<form action="/people/find" method="post">
    <input type="text" name="name" placeholder="name"/>
    <input type="text" name="tel" placeholder="tel"/>
    <input type="submit" value="Find">
</form>
```
* INDEX
```html
<h1>人員管理系統</h1>

<ol>
    <li><a href="/public/hw4(add).html">註冊 (Add)</a></li>
    <li><a href="/public/hw4(find).html">登入 (Find)</a></li>
</ol>

```
