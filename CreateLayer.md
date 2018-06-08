# 层(Layer)创建

这里以创建`LayerLogin`层为例。

## Layer的作用

在`Bug`中，将整个项目划分为`Scene`-`Layer`-`Model`的模式。其中，Layer负责画面实现，所有绘画逻辑和部分游戏逻辑写在Layer中，也就是说Layer相当于一个UI层。

Layer只负责画面实现，作为Scene的子节点，其余工作均交给Scene实现。

## Layer的声明

自定义的Layer层需要继承`LayerBase`类，这是一个继承于`Layer`的扩展类，增加了更新层的回调调用、设置和获取层活跃状态、设置和获取层的可视状态等方法。

**Layer的头文件和源文件均不需要`include "cocos2d.h"`和`USING_NS_CC`，头文件只需要`include "LayerBase.h"`，源文件只需引入相应的头文件。**

```cpp
#ifndef __LAYER_LOGIN_H__
#define __LAYER_LOGIN_H__

#include "LayerBase.h"

class LayerLogin final : public LayerBase
{
public:
    static LayerBase* createLayer();
    
    virtual bool init() override;

    // 登陆按钮事件
    void logIn(Ref* pSender);
    // 跳转注册事件
    void turnToRegister(Ref* pSender);

    CREATE_FUNC(LayerLogin);
};

#endif // __LAYER_LOGIN_H__
```

需要注意的是，**项目中所有关于Layer的类型的基类，均使用`LayerBase`**，即相当于`Layer`已被隐藏。`LayerBase`可以实例化，但是实例化该类是没有意义的，甚至可能导致各种异常。

## Layer页面调度

`LayerBase`的声明如下：

```cpp
class LayerBase : public Layer
{
public:
    LayerBase();

    virtual void setActive(bool active);

    bool getActive();
    bool getVisible();
    void setVisible(bool visible) override;

private:
    bool active;
    bool visible;

protected:
    virtual void updateLayer() final;
    virtual void updateScene() final;
};
```

其中`active`表明该层是否活跃，`visible`表明该层是否可见。与可视相关的设置方法`setVisible`是重写`Layer`同名方法的结果，其余都是在`LayerBase`中首先出现。

**层的活跃和可见属性都需要手动设置。**

可以观察到`setActive`方法是虚函数，是属于动态绑定。该方法在子类中可以被重写，而用于处理页面调度。比如层中有个计时器调度器，需要在页面不活跃的时候停止计时，那么就可以在该方法里面取消调度。

```cpp
void LayerTest::setActive(bool active)
{
    if (active == false)
    {
        // pause schedule
    }
    else
    {
        // resume schedule
    }
    LayerBase::setActive(active);
}
```

## Layer层管理

Layer是属于模块化的层，其本身不应该能够控制别的层，如果需要进行层之间的管理，比如层跳转、z-Order变化、弹出其他层，就需要依赖该层所属的场景Scene来管理。

`LayerBase`类中提供了方法`updateLayer`用于将管理权交给其所属场景负责，该方法会调用场景相应的`updateLayer`方法，代码实现如下：

```cpp
void LayerBase::updateLayer()
{
    auto scene = (SceneBase*) this->getParent();
    if (scene != nullptr)
    {
        scene->updateLayer();
    }
}
```

比如我们需要从`LayerLogin`跳转到`LayerRegister`，那么我们只需在相应的函数里面简单处理，然后最终层的管理由场景负责。

```cpp
void LayerLogin::turnToRegister(Ref* pSender)
{
    if (this->getActive())
    {
        this->updateLayer();
    }
}
```

当然，这里实际上不需要对`active`作判断，因为`active`和`visible`在这个逻辑里面是相同的。但是在别的情况下，不能忽视对`active`的判断。

在对应的Scene中，我们通过`updateLayer`方法对Layer层进行管理。

```cpp
void SceneLoginAndRegister::updateLayer()
{
    if (layerLogin->getActive())
    {
        layerLogin->setActive(false);
        layerLogin->setVisible(false);
        layerRegister->setVisible(true);
        layerRegister->setActive(true);
    }
    else if (layerRegister->getActive())
    {
        layerRegister->setActive(false);
        layerRegister->setVisible(false);
        layerLogin->setVisible(true);
        layerLogin->setActive(true);
    }
}
```

**注：`updateLayer`也可以考虑传参，使用参数来存储一些状态，不过暂时没有一个好的方案，如果有建议可以提出。**

## Scene场景切换

Layer通过`updateScene`方法来通知所属的Scene场景需要执行切换场景的动作。`LayerBase`的`updateScene`会调用所属场景的`updateScene`方法。

```cpp
void LayerBase::updateScene()
{
    auto scene = (SceneBase*) this->getParent();
    if (scene != nullptr)
    {
        scene->updateScene();
    }
}
```

而当我们需要执行场景切换的时候， Layer要做的只是通知Scene，具体场景切换应该交给Scene负责。

```cpp
void LayerLogin::loginEvent(Ref* pSender)
{
    this->updateScene();
}
```

**注：`updateScene`也可以考虑传参，使用参数来存储一些状态，不过暂时没有一个好的方案，如果有建议可以提出。**

