把照片放进这个 photos 文件夹，页面会自动加载为相册初始照片：

方式一（推荐）：manifest.json
  在 photos/ 下新建 manifest.json，内容为文件名数组，例如：
  ["全家福.jpg", "旅行.png", "聚会.webp"]

方式二（顺序命名）：
  直接按 photos/01.jpg、photos/02.jpg ... photos/24.jpg 命名
  （支持 jpg / jpeg / png / webp，遇到第一个空缺编号即停止）

说明：
- 照片加载后会替换页面内置的默认星空占位图
- 需要通过 http(s) 访问（如 GitHub Pages）才能生效，
  本地双击 file:// 打开时浏览器安全限制不允许读取，会回退为默认图
- 在相册面板中删除这里加载的照片，会记在浏览器里，不影响磁盘文件
