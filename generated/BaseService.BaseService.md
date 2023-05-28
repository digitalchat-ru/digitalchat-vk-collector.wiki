# Class: BaseService<Events\>

[BaseService](../wiki/BaseService).BaseService

## Type parameters

| Name | Type |
| :------ | :------ |
| `Events` | extends `Record`<`string`, (...`args`: `any`[]) => `void`\> = {} |

## Hierarchy

- [`AbstractService`](../wiki/BaseService.AbstractService)<[`BaseServiceProps`](../wiki/BaseService.BaseServiceProps)\>

  ↳ **`BaseService`**

  ↳↳ [`ProcessingCacheService`](../wiki/ProcessingCacheService.ProcessingCacheService)

  ↳↳ [`ProcessingService`](../wiki/ProcessingService.ProcessingService)

  ↳↳ [`RedisService`](../wiki/RedisService.RedisService)

  ↳↳ [`VkAuthService`](../wiki/VkAuthService.VkAuthService)

  ↳↳ [`VkService`](../wiki/VkService.VkService)

## Table of contents

### Constructors

- [constructor](../wiki/BaseService.BaseService#constructor)

### Properties

- [emitter](../wiki/BaseService.BaseService#emitter)
- [logger](../wiki/BaseService.BaseService#logger)

### Methods

- [emit](../wiki/BaseService.BaseService#emit)
- [on](../wiki/BaseService.BaseService#on)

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

[AbstractService](../wiki/BaseService.AbstractService).[constructor](../wiki/BaseService.AbstractService#constructor)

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

▸ **emit**<`U`\>(`event`, `listener`): [`BaseService`](../wiki/BaseService.BaseService)<`Events`\>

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

[`BaseService`](../wiki/BaseService.BaseService)<`Events`\>

#### Defined in

[src/services/BaseService.ts:23](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L23)

___

### on

▸ **on**<`U`\>(`event`, `listener`): [`BaseService`](../wiki/BaseService.BaseService)<`Events`\>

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

[`BaseService`](../wiki/BaseService.BaseService)<`Events`\>

#### Defined in

[src/services/BaseService.ts:18](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L18)
