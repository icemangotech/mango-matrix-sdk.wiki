### 对接准备
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;如果需要接入`游戏分发(navigate)`相关功能，需要与我方运营对接好需求。确定好分发抽屉(或其他表现形式)的样式，确定好需要多少个分组。  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;由于跳转声明列表不能在线控制，所以每次我方需要更新声明列表时，开发者需要提供下次发布的版本号，我方会提供配置好的声明列表代码给开发者配置进下个版本中。  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;需要注意的是，虽然微信的跳转声明列表限制为10个，但是`mango-matrix`平台可以使用间接跳转的方式让获取到的跳转单元远多于10个。
### 每个跳转单元的定义如下：  
```ts
type NAVIGATE_BOX_ITEM_TYPE = {
    id: string;  // 游戏标识，用于上报用户的点击/跳转事件
    pic: string;  // 游戏图片1（长方形带名字的图片）
    icon: string;  // 游戏图片2（正方形不带名字的图片）
    name: string;  // 名称
    appId: string;  // 微信appId
    query: string;  // 跳转所需加上的query参数
    path: string;  // 跳转路径
    extraData: any; // 跳转时传入微信接口内的extraData对象
    envVersion: string; // 跳转时传入微信接口内的envVersion参数，一般为release
};
```
### 包含跳转单元的数据结构如下：
```ts
{
    navigate: NAVIGATE_BOX_ITEM_TYPE; // 单独的一个跳转单元，目前很少用到
    navigate_list: Array<NAVIGATE_BOX_ITEM_TYPE>; // 主列表，一般游戏只需要该项，由许多跳转单元按运营配置的顺序组成的列表
    box_layout: { // 如果单一的列表无法满足需求，可以从这里获得多个列表
        highlight: Array<NAVIGATE_BOX_ITEM_TYPE>; // 推荐分组，类似于主列表，是另一个由许多跳转单元按运营配置的顺序组成的列表
        category: Array<{ // 如果主列表与推荐分组仍然不能满足需求，那么可以从该数组中获取许多分组
            "name": string; // 分组名
            "icon": string; // 分组icon
            "list": Array<NAVIGATE_BOX_ITEM_TYPE>; // 该分组中包含的跳转单元
        }>;
    };
}
```
### 可以获取跳转单元分组的接口如下：
- `matrix.login()` 登录
- `matrix.onAuth()` 授权
- `matrix.getGameConfig()` 获取GameConfig（该方法虽然未登录的情况下也可以调用，但未登录时获取的值与登录之后存在区别）
### 用户行为上报
- 点击了某个跳转单元
```ts
matrix.BuriedPoint.onNavigateBoxItemClick(id: string);
```
- 点击某个跳转单元后，继续点击了确认跳转
```ts
matrix.BuriedPoint.onNavigateBoxItemConfirm(id: string);
```