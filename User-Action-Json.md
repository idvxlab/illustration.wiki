# 用户行为 Json 定义
## 结构
```JSON
{
  "taxonomy": "",
  "type": "",
  "parameters": {}
}
```

## 实例
### 画布级别

#### 添加删除元素
```JSON
{
  "taxonomy": "canvas",
  "type": "add",
  "parameters": {
    "id": "",
    "name": ""
  }
}
```
* "type": "add" or "delete"
- [ ] Q1 元素图层顺序？那要加图层排序功能
- [ ] Q2 元素属性？不区分元素是一个矩形还是个path
- [ ] Q3 type 之前只写了 add delete 这里是否需要 rename？ sort？

#### 画布比例
```JSON
{
  "taxonomy": "canvas",
  "type": "ratio",
  "parameters": {
    "size": "1:1",
  }
}
```
* "size": "1:1" "3:2" "4:3" "16:9"

### 元操作
#### 撤销 重做 重制
```JSON
{
  "taxonomy": "mate",
  "type": "redo",
  "parameters": {}
}
```
* type: "redo", "undo" or "reset"
* parameters
- [ ] Q1 元操作是否需要额外的参数，我人物有用户 uuid 和操作时间的记录就不需要了吧
- [ ] Q2 reset的话是reset到上一次保存的地方？那还需要有版本的概念吗？

### 元素操作
- [ ] Q1 这里最开始给出的是单一的元素操作，但是应该是和时间轴的操作结合起来才有意义吧，建议以时间轴关键帧的操作为主线将对元素的操作放入 parameters 当中
- [ ] Q2 是否需要时间轴操作的记录，如将时间轴的延长缩短

#### 添加关键帧
```JSON
{
  "taxonomy": "keyframe",
  "type": "add",
  "parameters": {
    "layerId": ""
  }
}
```
- [ ] Q2 parameters - layer 需要作用图层id吗？

#### 删除关键帧
```JSON
{
  "taxonomy": "keyframe",
  "type": "delete",
  "parameters": {}
}
```
- [ ] Q3 这里问题和 canvas delete 同理

#### 编辑关键帧
```JSON
{
  "taxonomy": "keyframe",
  "type": "edit",
  "parameters": {
    "type": ""
  }
}
```
- [ ] Q4 这里可以记录下关键帧起始位置和结束位置的改变，以及编辑补间动画的效果

### 元素级别其他操作
- [ ] Q1 是否要和关键帧关联起来

#### 改变填充颜色、描边颜色
```JSON
{
  "taxonomy": "element",
  "type": "fill_color",
  "parameters": {
    "from": "#f00",
    "to": "#600",
  }
}
```
* "type": "fill_color" or "stroke_color"

#### 改变填充透明度、描边透明度
```JSON
{
  "taxonomy": "element",
  "type": "fill_alpha",
  "parameters": {
    "from": "#f00",
    "to": "#600",
  }
}
```
* "type": "fill_alpha" or "stroke_alpha"

- [ ] Q2 这里涉及主题色统一改变，parameters 中添加 type 来表示颜色分组情况？

#### 改变坐标位置
```JSON
{
  "taxonomy": "element",
  "type": "position",
  "parameters": {
    "from": [0, 30],
    "to": [10, 20],
  }
}
```
- [ ] Q3 元素中心点位置不区分 x y 直接用数组的形式表示 [x, y]

#### 改变宽度高度
```JSON
{
  "taxonomy": "element",
  "type": "position",
  "parameters": {
    "from": [20, 30],
    "to": [10, 20],
  }
}
```
- [ ] Q4 这里和坐标位置一样，同样是一起来改变宽度和高度 [width, height]

#### 旋转
```JSON
{
  "taxonomy": "element",
  "type": "rotation",
  "parameters": {
    "float": -10,
    "origin": [10, 30],
    "position": [100, 300]
  }
}
```
* float: +正值表示顺时针；-负值表示逆时针
* origin: 代表旋转中心点数组里表示 [x, y]
* position: 表示元素的中心点在画布的位置 [x, y]

- [ ] 改变形状？描边宽度？
