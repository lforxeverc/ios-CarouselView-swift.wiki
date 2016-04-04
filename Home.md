基于swift的ios轮播图实现。可以快速创建一个轮播图。
使用：
1、直接使用storyboard拖动生成ESCarouselView，并设置outlet然后设置调用setAdapter(urls:[String])
2、在ViewController中通过代码生成ESCarouselView，然后调用setAdapter(urls:[String])并添加到当前view。ie：
let v = ESCarouselView(frame: CGRectMake(0, 0, 300, 300), delegate: self)
        self.view.addSubview(v)
        v.setAdapter(urls)