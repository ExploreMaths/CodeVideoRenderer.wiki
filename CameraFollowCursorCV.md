## CameraFollowCursorCV

```python
class CameraFollowCursorCV(
    video_name: str = "CameraFollowCursorCV",
    code_string: str = None,
    code_file: str = None,
    language: PygmentsLanguage = None,
    renderer: Literal['cairo', 'opengl'] = 'cairo',
    line_spacing: float | int = DEFAULT_LINE_SPACING,
    interval_range: tuple[float | int, float | int] = (DEFAULT_TYPE_INTERVAL, DEFAULT_TYPE_INTERVAL),
    camera_scale: float | int = 0.5
)
```

该类继承并封装了Manim的场景逻辑，自动处理光标移动、换行、缩进以及摄像机的运动轨迹。

> [!NOTE]
>
> 该类会使用`typeChecker()`自动检查您传入的参数类型是否正确。

### 参数说明

`video_name`

- 输出视频的文件名（不含扩展名）

- 默认值：`"CameraFollowCursorCV"`

- 必须提供，不能为空

`code_string`

- 要动画化的代码字符串

- 默认值：`None`

- 与`code_file`参数互斥，只能提供一个

- 如果提供，将直接使用此字符串作为代码内容

- 必须包含有效的`ASCII`字符

`code_file`

- 包含代码的文件路径

- 默认值：`None`

- 与`code_string`参数互斥，只能提供一个

- 如果提供，将从指定文件读取代码内容

- 文件必须使用`GBK`编码，且只包含`ASCII`字符

`language`

- 代码的编程语言类型，用于语法高亮

- 默认值：`None`

- 使用`Pygments`支持的语言标识符（如`'python'`, `'javascript'`, `'java'`等）

- 如果为`None`，则不进行语法高亮

`renderer`

- 渲染器类型

- 默认值：`'cairo'`

- `'cairo'`：CPU渲染器，兼容性更好

- `'opengl'`：GPU渲染器，渲染速度更快

`line_spacing`

- 代码行之间的间距

- 默认值：`DEFAULT_LINE_SPACING`

- 必须大于`0`

`interval_range`

- 字符输入的时间间隔范围（秒）

- 默认值：`(DEFAULT_TYPE_INTERVAL, DEFAULT_TYPE_INTERVAL)`

- 元组格式：`(最小间隔, 最大间隔)`

- 每个字符的输入时间会在此范围内随机选择

- 必须大于等于`1/帧率`（约`0.033`秒）

- 第一个值必须小于等于第二个值

`camera_scale`

- 摄像机缩放比例

- 默认值：`0.5`

- 控制摄像机视图的大小

- 值越小，摄像机视图越近

## render

```python
 def render(output: bool = DEFAULT_OUTPUT_VALUE) -> None
```

渲染视频。

### 参数说明

`output`

- 是否在控制台输出渲染进度信息

- 默认值：`DEFAULT_OUTPUT_VALUE`

- `True`：显示详细的渲染进度和日志

- `False`：静默渲染，不输出任何信息