错误：Uncaught Invariant Violation: _registerComponent(...): Target container is not a DOM element.

将页面中引用 bundle.js 的 script 标签，放到被 render 的 dom 节点的后面，如
```
<div id="root"></div>
<script src="./js/main.bundle.js"></script>
```