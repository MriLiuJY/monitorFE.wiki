## 引入

```js
<script>
var config = {
  // your config
};
    
var script = document.createElement("script");
script.src = `https://test.com/monitor.0.0.1-beta.js`;
document.body.appendChild(script);
script.addEventListener('load', (e) => {
  initMonitor(config);
});
</script>
```