# Class: BaseService<Events\>

[services](../wiki/services).BaseService

## Type parameters

| Name | Type |
| :------ | :------ |
| `Events` | extends `Record`<`string`, (...`args`: `any`[]) => `void`\> = {} |

## Hierarchy

- [`AbstractService`](../wiki/services.AbstractService)<[`BaseServiceProps`](../wiki/services.BaseServiceProps)\>

  ↳ **`BaseService`**

  ↳↳ [`ProcessingCacheService`](../wiki/services.ProcessingCacheService)

  ↳↳ [`ProcessingService`](../wiki/services.ProcessingService)

  ↳↳ [`RedisService`](../wiki/services.RedisService)

  ↳↳ [`VkAuthService`](../wiki/services.VkAuthService)

  ↳↳ [`VkService`](../wiki/services.VkService)

## Table of contents

### Constructors

- [constructor](../wiki/services.BaseService#constructor)

### Properties

- [emitter](../wiki/services.BaseService#emitter)
- [logger](../wiki/services.BaseService#logger)

### Methods

- [emit](../wiki/services.BaseService#emit)
- [on](../wiki/services.BaseService#on)

## Constructors

### constructor

• **new BaseService**<`Events`\>(`props`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Events` | extends `Record`<`string`, (...`args`: `any`[]) => `void`\> = {} |

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | `any` |

#### Overrides

[AbstractService](../wiki/services.AbstractService).[constructor](../wiki/services.AbstractService#constructor)

#### Defined in

[src/services/BaseService.ts:28](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L28)

## Properties

### emitter

• **emitter**: `EventEmitter`

#### Defined in

[src/services/BaseService.ts:16](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L16)

___

### logger

• **logger**: `Logger`

#### Defined in

[src/services/BaseService.ts:15](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L15)

## Methods

### emit

▸ **emit**<`U`\>(`event`, `listener`): [`BaseService`](../wiki/services.BaseService)<`Events`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `U` | extends `string` \| `number` \| `symbol` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `U` |
| `listener` | `Events`[`U`] |

#### Returns

[`BaseService`](../wiki/services.BaseService)<`Events`\>

#### Defined in

[src/services/BaseService.ts:23](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L23)

___

### on

▸ **on**<`U`\>(`event`, `listener`): [`BaseService`](../wiki/services.BaseService)<`Events`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `U` | extends `string` \| `number` \| `symbol` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `U` |
| `listener` | `Events`[`U`] |

#### Returns

[`BaseService`](../wiki/services.BaseService)<`Events`\>

#### Defined in

[src/services/BaseService.ts:18](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L18)
