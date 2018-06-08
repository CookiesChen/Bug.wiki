# 场景(Scene)创建

这里以创建`SceneLoginAndRegister`场景为例。

## Scene的作用

在`Bug`中，将整个项目划分为`Scene`-`Layer`-`Model`的模式。其中，场景负责层的管理、部分游戏逻辑，也就说Scene相当于一个Controller。

Scene不负责画面实现，画面实现交给Layer负责，Scene可以加载Layer，实际上就相当于Layer的组合。用户输入控制可以交给Scene负责，也可以交给Layer负责。

## Scene的声明

自定义的Scene场景需要继承`SceneBase`类，这是一个继承于`Scene`的抽象类，要求继承它的子类都必须实现`updateLayer`方法。

**Scene的头文件和源文件均不需要`include "cocos2d.h"`和`USING_NS_CC`，头文件只需要`include "SceneBase.h"`，源文件只需引入相应的头文件。**

鉴于大多数Scene场景都不能脱离Layer工作，所以通常需要`include "LayerBase.h"`。

```cpp
#ifndef __SCENE_LOGIN_AND_REGISTER_H__
#define __SCENE_LOGIN_AND_REGISTER_H__

#include "LayerBase.h"
#include "SceneBase.h"

class SceneLoginAndRegister final : public SceneBase
{
public:
    static SceneBase * createScene();

    virtual bool init() override;
    virtual void updateLayer() override;

    CREATE_FUNC(SceneLoginAndRegister);

private:
    LayerBase* layerLogin;
    LayerBase* layerRegister;
    LayerBase* layerBackground;
};

#endif // __SCENE_LOGIN_AND_REGISTER_H__
```

需要注意的是，**项目中所有关于Scene的类型的基类，均使用`SceneBase`**，即相当于`Scene`已被隐藏。`SceneBase`不能实例化，因为该类为抽象类。

## Layer层管理

Layer是属于模块化的层，其本身不应该能够控制别的层，如果需要进行层之间的管理，比如层跳转、z-Order变化、弹出其他层，就需要依赖该层所属的场景Scene来管理。

在`SceneBase`中有声明纯虚函数`updateLayer`：

```cpp
class SceneBase : public Scene
{
public:
    virtual void updateLayer() = 0;
    virtual void updateScene() = 0;
};
```

该方法必须在自定义Scene场景类中实现，用于Layer层管理。该方法会在层需要被管理的时候，由层自发发起回调调用。

比如，在`SceneLoginAndRegister`中，通过Layer的active状态来决定如何管理层。

```cpp
void SceneLoginAndRegister::updateLayer()
{
    if (layerLogin->getActive())
    {
        ((LayerLoginAndRegisterBackground*) layerBackground)->transition();
        layerLogin->setActive(false);
        layerLogin->setVisible(false);
        layerRegister->setVisible(true);
        layerRegister->setActive(true);
    }
    else if (layerRegister->getActive())
    {
        ((LayerLoginAndRegisterBackground*) layerBackground)->transition();
        layerRegister->setActive(false);
        layerRegister->setVisible(false);
        layerLogin->setVisible(true);
        layerLogin->setActive(true);
    }
}
```

**注：`updateLayer`也可以考虑传参，使用参数来存储一些状态，不过暂时没有一个好的方案，如果有建议可以提出。**

## Scene场景切换

当Layer触发场景切换的动作时，会通知场景，并调用场景类的`updateScene`方法。

在`SceneBase`中有声明纯虚函数`updateScene`：

```cpp
class SceneBase : public Scene
{
public:
    virtual void updateLayer() = 0;
    virtual void updateScene() = 0;
};
```

该方法必须在自定义Scene场景类中实现，用于场景切换。

```cpp
void SceneLoginAndRegister::updateScene()
{
    if (layerLogin->getActive())
    {
        Director::getInstance()->replaceScene(SceneMenu::createScene());
    }
}
```

**注：`updateScene`也可以考虑传参，使用参数来存储一些状态，不过暂时没有一个好的方案，如果有建议可以提出。**

