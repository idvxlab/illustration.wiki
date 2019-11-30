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
  "parameters": {}
}
```
* "type": "add" or "delete"

- [ ] Q1 这里是否需要添加元素的信息，例如 id type name 这些如果素材上有的，可以直接带过来，如果素材上没有的话就是默认的一些名字，其实没有什么表意
- [ ] Q2 type 之前只写了 add delete 这里是否需要 rename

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
- [ ] Q1 这里最开始给出的是单一的元素操作，但是应该是和时间轴的操作结合起来才有意义吧，建议以时间轴的操作为主线将对元素的操作放入 parameters 当中

#### 添加关键帧
```JSON
{
  "taxonomy": "keyframe",
  "type": "add",
  "parameters": {
    "from": 1000,
    "to": 3000,
    "layer": ""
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

#### 元素级别其他操作
```JSON
{
  "taxonomy": "keyframe",
  "type": "edit",
  "parameters": {
    "type": ""
  }
}
```