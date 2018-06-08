# C++风格

## Global

禁止使用`cocos2d::`前缀引用Cocos2d-x的内容，而是应该使用`USING_NS_CC`宏来声明这个命名空间，然后再直接使用Cocos2d-x的内容。(**注：一般情况下，均不需要`include "cocos2d.h"`和`USING_NS_CC`，具体详见Scene、Layer类的创建**)

## Class

### 文件

每个类对应编写相应的`cpp`源文件和`h`头文件，头文件中不得出现定义。

对于每个头文件必须使用预处理指令防止重复包含，不得采用`#program once`方式，而是采用`#define`宏的方式。其宏名根据文件名定义，比如文件`SceneLoginAndRegister.h`：

```cpp
#ifndef __SCENE_LOGIN_AND_REGISTER_H__
#define __SCENE_LOGIN_AND_REGISTER_H__

/* ... */

#endif // __SCENE_LOGIN_AND_REGISTER_H__
```

`#endif`后的注释用于标明该语句对应的`#ifndef`/`#ifdef`/`#if`语句是哪句，不可忽视。

文件名要保存和类名一致，因此不得出现不同目录下相同文件名的情况。

### 声明和定义

类的名字采用帕斯卡命名法，既名字中不存在下划线，对于每个单词首字母为大写。如下：

```cpp
class SceneLoginAndRegister final : public SceneBase
{
};
```

对于创建的类，默认考虑为其标明`final`关键词，只有在该类切确被继承的时候，再删去`final`关键词。

对于需要重载的函数，需要标明`override`关键词以避免书写错误。对于父类中的虚函数，如果没有特殊用途，子类继承的时候也需要标明`virtual`关键词。如下：

```cpp
class SceneLoginAndRegister final : public SceneBase
{
public:
    static Scene * createScene();

    virtual bool init() override;
    virtual void updateLayer() override;

    CREATE_FUNC(SceneLoginAndRegister);
};
```

### 成员函数、成员变量

成员函数、公有成员变量、保护成员变量的名字采用驼峰命名法，即名字中不存在下划线，对于第一个单词首字母小写，其余单词的首字母为大写，如下：

```cpp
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
```

私有成员变量的名字建议采用驼峰命名法，但也可以在驼峰命名之前加上一个下划线。

对于成员的调用，有如下的规定：

* 成员函数在类内部的调用必须使用`this`指针调用。
* 成员变量在类内部的调用不得使用`this`指针调用。
* 对于成员变量初始化或参数名和成员变量名一致时，成员变量允许使用`this`指针调用。

```cpp
layerLogin = LayerLogin::createLayer();
layerRegister = LayerRegister::createLayer();
layerBackground = LayerLoginAndRegisterBackground::createLayer();

this->addChild(layerLogin, 10, "Login");
this->addChild(layerRegister, 10, "Register");
this->addChild(layerBackground, 9, "Background");
```

```cpp
void LayerBase::setActive(bool active)
{
    this->active = active;
}
```

### 局部变量

局部变量采用驼峰命名法。

