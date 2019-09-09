# Matrix.Purchase

`^2.0.0-rc2`

支付模块相关方法通过 `Matrix.Purchase` 调用

## 获取商品列表

```typescript
/**
 * 获取商品列表
 * @param key 与后台事先约定的项目名，为空则返回全部商品
 */
function fetchGoodsList(key?: string): Promise<{ goods: Goods }>;
```

`Goods` 类型定义

```typescript
interface Goods {
  [key: string]:
    | {
        /** 固定价格 */
        type: "fixed";
        /** 价格，单位为分 */
        price: number;
      }
    | {
        /** 可变价格 */
        type: "variable";
        /** 价格，单位为分 */
        prices: number[];
        /** 档位 */
        par: string[];
      };
}
```

## 预下单接口

此接口在微信小程序会自动调起微信支付，在公众号及其他网页类型中会返回二维码地址（详见下）

```typescript
/**
 * 预下单，该接口会自动调起微信小程序支付，返回支付结果
 * @param key 为与后台事先约定的支付项目，如vip、gold(金币)等
 * @param par 为与后台事先约定的订单参数，若无par则缺省
 * @param cp_id 开发者指定的订单号，可以缺省
 * @param channel 支付通道id，该项暂时缺省
 */
function onPreOrder(
  key: string,
  par?: string,
  cp_id?: string,
  channel?: any
): Promise<PreOrderParams>;
```

`PreOrderParams` 类型定义（若支付方式为拉起客服或跳转到收银台小程序，SDK会自动拉起这些操作）

```typescript
type PreOrderParams = { id: any; price: number; cp_id?: string } & (
  | {
      /** 公众号及其他 */
      type: "web";
      params: {
        /** 跳转地址，若当前环境无法直接拉起公众号支付，该项为需要跳转到的地址 */
        url: string;
        /** 跳转地址的二维码图片地址 */
        url_qr_code: string;
      };
    }
  | {
      /** 微信小程序 */
      type: "wmp";
      /**
       * 参见小程序官方文档
       * @see https://pay.weixin.qq.com/wiki/doc/api/wxa/wxa_api.php?chapter=7_7&index=5
       */
      params: {
        timeStamp: string;
        nonceStr: string;
        package: string;
        signType: string;
        paySign: string;
        appId: string;
      };
    });
```

## 查询订单支付是否成功

用户支付成功后，可以执行此接口查询订单支付状态。(若接入了平台的存档系统，则前端 **不要** 依据查询结果来直接修改用户的数据，要使用下面的 `settleOrder` 接口来处理支付成功的操作)

```typescript
/**
 * @param param.id 订单 ID，与 cp_id 二选一
 * @param param.cp_id cp_id，与 id 二选一
 */
function queryOrderStatus(param: {
  id?: any;
  cp_id?: string;
}): Promise<{
  /** 0处理中或失败，1支付成功，2已退款 */
  status: 0 | 1 | 2;
  settled: boolean;
}>;
```

## 把某个订单标记为“已处理”

`extra` 项表示若该订单状态为支付成功且该订单未被标记为已处理，对于 `user_game_data.extra` 的操作，见 [键值对存储相关定义](https://github.com/icemangotech/mango-matrix-sdk/wiki/%E9%94%AE%E5%80%BC%E5%AF%B9%E5%AD%98%E5%82%A8%E7%9B%B8%E5%85%B3%E5%AE%9A%E4%B9%89)。

```typescript
/**
 * 把某个订单标记为“已处理”
 * @param param.id 订单 ID，与 cp_id 二选一
 * @param param.cp_id cp_id，与 id 二选一
 * @param param.extra 同 Matrix.submitExtra
 * @param param.return_user_game_data 为 0 时返回值不含 `user_game_data` ，减轻服务器压力
 */
function settleOrder(param: {
  extra: T;
  return_user_game_data: 0 | 1;
  id?: any;
  cp_id?: string;
}): Promise<{
  /** 为true表示更改标记成功，为false表示该订单已为“已处理”状态 */
  success: boolean;
  user_game_data?: UserGameData<T>;
}>;
```

## 获取所有已成功支付，但是“未处理”的订单

```typescript
/**
 * @param key 与后台事先约定的项目名
 */
function fetchUnsettledOrder(
  key?: string
): Promise<{
  orders: {
    [key: string]: Array<{
      id: any;
      key: string;
      par: string;
      price: number;
      cp_id?: string;
    }>;
  };
}>;
```

## 基于定位判断当前内购是否可用

``` typescript
function isPurchaseAvailable(): boolean
```
