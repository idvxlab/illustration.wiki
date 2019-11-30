# SVG 语义化标签

```xml
<svg data-name="亚洲人" data-type="人物" data-id="b9bf6650-716f-405e-b16b-128ee0039b2f">
  <g data-name="脸部">
    ...
  </g>
  <path data-name="项链" data-fill-color-type="primary" data-stroke-color-type="warning"></path>
</svg>
```

## 标签属性说明
### `data-name` 
* 适用级别：svg group element
* 注明一个可读性的名字
* 非必填，如果没有，可以以一个规则来默认命名。类似 svg1 group1 path1 等

### `data-type`
* 适用级别：svg
* 表明 svg 素材的类型，例如 人物、场景、配件 等
* 非必填，而且这个有些针对现有 case

### `data-id`
* 适用级别：svg group element
* 在程序中用于标记动画针对的目标
* 非必填，如果没有就用 uuid 生成，如果现有素材可以直接给出

### `data-fill-color-type` 和 `data-stroke-color-type`
* 适用级别：element
* 用于表示该元素填充（描边）的颜色属于某个分组，例如 primary warning info 等，在改变的时候如果找到这个选项可以让用户选择只作用于单个元素还是作用于该类颜色，如果选择作用于单个，则该元素的该属性失效
* 非必填

### `data-fill-opacity-type`
- [ ] 问题1 这里透明度的属性是否要和颜色一起变

## 图层解析 
### 原则：广度优先
会先只找下面的一层，不管该层级到 group 还是 path，如果是 group 当选择后可以按同样的原则再往下寻找一层
- [ ] 问题2 产品交互设计
- [ ] 问题3 在 group 的时候添加一个透明 rect 作为背景 
- [ ] 问题4 这里有一个产品问题，拖上来的元素是否先按照一个 group 来处理，而不做图层解析，如果需要的话再回到 问题2 看怎么做交互来往下寻找图层