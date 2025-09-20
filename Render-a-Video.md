你可以使用`CodeVideo`对象的`render`方法来生成视频，并在终端中查看视频的保存位置。<br/>
You can use the `render` method of the `CodeVideo` object to generate a video, and check the video's save location in the terminal.

```python
def render(output: bool = True) -> None
```

| 参数名<br/>Parameter Name | 说明<br/>Description | 默认值<br/>Default Value |
| ---- | ---- | :----: |
| `output` | 用于设置渲染时是否输出。<br/>Set whether to output during rendering. | `True` |

> [!NOTE]
> 视频生成时间可能略长，请耐心等待。<br/>Video generation may take a little time, please be patient.

**示例 Example**
```python
from CodeVideoRenderer import *
video = CodeVideo(code_string="print('Hello World!')", language='python')
video.render()
```

![CodeVideo.mp4](https://github.com/ZhuChongjing/CodeVideoRenderer/blob/main/README_files/CodeVideo.gif)
