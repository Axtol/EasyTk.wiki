window(object, width=200, height=150, change=True, bg="#d9d9d9", alpha=1.0, img="", fill="place", cge=True)：
"""
    |window()函数提供了几个参数来创建一个窗口(可以用来显示图片)。
    |这些参数意义如下：
    |   object:一个EWidget对象，实例化自EWidget类或者ETopLevel类
    |    width、height:指定组件的大小
    |    change:指定大小是否可变
    |    bg:指定背景色
    |    alpha:透明度
    |    img:图片
    |    fill:填充方式
    |    cge:图片随窗口大小变化而变化
----------------------------------------------------------------------------------------------------------------
    |取值如下：
    |    object:实例化窗口对象
    |    width, height:正整数
    |    change:布尔值
    |    bg:十六进制颜色代码
    |    alpha:介于0.0~1.0之间的浮点数
    |    img:文件对象
    |    fill:字符串，可选的项有"place(中间，填充整个屏幕)", "grid(左上角, 不填充)", "pack(左上角, 不填充, 与grid矛盾)"
    |    cge:布尔值,仅在fill == "place"时生效,建议设置为True，否则可能会出问题
"""