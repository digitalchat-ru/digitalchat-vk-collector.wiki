# Class: default<Events\>

[BaseService](../wiki/BaseService).default

## Type parameters

| Name | Type |
| :------ | :------ |
| `Events` | extends `Record`<`string`, (...`args`: `any`[]) => `void`\> = {} |

## Hierarchy

- [`AbstractService`](../wiki/BaseService.AbstractService)<[`BaseServiceProps`](../wiki/BaseService.BaseServiceProps)\>

  ↳ **`default`**

  ↳↳ [`default`](../wiki/ProcessingCacheService.default)

  ↳↳ [`default`](../wiki/ProcessingService.default)

  ↳↳ [`default`](../wiki/RedisService.default)

  ↳↳ [`default`](../wiki/VkAuthService.default)

  ↳↳ [`default`](../wiki/VkService.default)

## Table of contents

### Constructors

- [constructor](../wiki/BaseService.default#constructor)

### Properties

- [emitter](../wiki/BaseService.default#emitter)
- [logger](../wiki/BaseService.default#logger)

### Methods

- [emit](../wiki/BaseService.default#emit)
- [on](../wiki/BaseService.default#on)

## Constructors

### constructor

• **new default**<`Events`\>(`props`)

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

▸ **emit**<`U`\>(`event`, `listener`): [`default`](../wiki/BaseService.default)<`Events`\>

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

[`default`](../wiki/BaseService.default)<`Events`\>

#### Defined in

[src/services/BaseService.ts:23](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L23)

___

### on

▸ **on**<`U`\>(`event`, `listener`): [`default`](../wiki/BaseService.default)<`Events`\>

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

[`default`](../wiki/BaseService.default)<`Events`\>

#### Defined in

[src/services/BaseService.ts:18](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L18)
