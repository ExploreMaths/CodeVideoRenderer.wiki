本库用于生成输入代码的视频，相机会跟随光标移动。<br/>
This library is used to generate videos of input code, with the camera following the cursor movement.

> [!Tip]
> 视频生成时间可能略长，请耐心等待。<br/>Video generation may take a little time, please be patient.

软件支持 Software Support：[$`\text{Manim}`$
](https://www.manim.community)(^1)

(^1): Animation engine for explanatory math videos.

> [!IMPORTANT]
> 使用`manim`进行动画渲染，使用前请确保`manim`能够正常运行。<br/>
Animation rendering is done with `manim`, please ensure `manim` runs properly before use.

命令行安装：<br/>
Command Line Installation：
```bash
pip install CodeVideoRenderer
```

发现任何问题请发送至[我的邮箱](mailto:zhuchongjing_pypi@163.com)，欢迎大家来找茬，我们会尽快修复。<br/>
If you encounter any issues, please send an email to [my email address](mailto:zhuchongjing_pypi@163.com). We welcome bug feedback, and we will fix them as soon as possible.

<details>
    <summary>本次更新内容<br/>Update Content for This Version</summary>

<br/>

> **修复 Fixes**
> - 代码偏移（`manim`自带bug）<br/>
>   Code offset (built-in `manim` bug)
> - 换行时相机不及时移动<br/>
>   Camera not moving promptly during line breaks
> - 光标在换行时不在开头停顿<br/>
>   Cursor not pausing at the start when wrapping to a new line
> 
> **更新 Updates**
> - 每行代码首尾空白字符不参与动画，以免增加动画时长<br/>
>   Leading and trailing whitespace in each code line do not participate in the animation to avoid increasing the animation duration
> - 当前行背景宽度更改<br/>
>   Adjustment of the background width for the current line
> - 新增`line_spacing`参数用于更改行距<br/>
>   Added the new `line_spacing` parameter to adjust line spacing
> 
> **优化 Optimizations**
> - 终端渲染信息<br/>
>   Terminal rendering information
> - 相机移动<br/>
>   Camera movement
</details>