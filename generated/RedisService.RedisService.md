# Class: RedisService

[RedisService](../wiki/RedisService).RedisService

## Hierarchy

- [`BaseService`](../wiki/BaseService.BaseService)

  ↳ **`RedisService`**

## Table of contents

### Constructors

- [constructor](../wiki/RedisService.RedisService#constructor)

### Properties

- [client](../wiki/RedisService.RedisService#client)
- [emitter](../wiki/RedisService.RedisService#emitter)
- [globalPrefix](../wiki/RedisService.RedisService#globalprefix)
- [logger](../wiki/RedisService.RedisService#logger)

### Methods

- [connect](../wiki/RedisService.RedisService#connect)
- [emit](../wiki/RedisService.RedisService#emit)
- [key](../wiki/RedisService.RedisService#key)
- [on](../wiki/RedisService.RedisService#on)

## Constructors

### constructor

• **new RedisService**(`props`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`RedisServiceServiceProps`](../wiki/RedisService.RedisServiceServiceProps) |

#### Overrides

[BaseService](../wiki/BaseService.BaseService).[constructor](../wiki/BaseService.BaseService#constructor)

#### Defined in

[src/services/RedisService.ts:14](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/RedisService.ts#L14)

## Properties

### client

• **client**: `RedisClientType`

#### Defined in

[src/services/RedisService.ts:11](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/RedisService.ts#L11)

___

### emitter

• **emitter**: `EventEmitter`

#### Inherited from

[BaseService](../wiki/BaseService.BaseService).[emitter](../wiki/BaseService.BaseService#emitter)

#### Defined in

[src/services/BaseService.ts:16](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L16)

___

### globalPrefix

• **globalPrefix**: `string`

#### Defined in

[src/services/RedisService.ts:12](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/RedisService.ts#L12)

___

### logger

• **logger**: `Logger`

#### Inherited from

[BaseService](../wiki/BaseService.BaseService).[logger](../wiki/BaseService.BaseService#logger)

#### Defined in

[src/services/BaseService.ts:15](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L15)

## Methods

### connect

▸ **connect**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Defined in

[src/services/RedisService.ts:27](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/RedisService.ts#L27)

___

### emit

▸ **emit**<`U`\>(`event`, `listener`): [`RedisService`](../wiki/RedisService.RedisService)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `U` | extends `never` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `U` |
| `listener` | {}[`U`] |

#### Returns

[`RedisService`](../wiki/RedisService.RedisService)

#### Inherited from

[BaseService](../wiki/BaseService.BaseService).[emit](../wiki/BaseService.BaseService#emit)

#### Defined in

[src/services/BaseService.ts:23](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L23)

___

### key

▸ **key**(`...key`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `...key` | `any`[] |

#### Returns

`string`

#### Defined in

[src/services/RedisService.ts:22](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/RedisService.ts#L22)

___

### on

▸ **on**<`U`\>(`event`, `listener`): [`RedisService`](../wiki/RedisService.RedisService)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `U` | extends `never` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `U` |
| `listener` | {}[`U`] |

#### Returns

[`RedisService`](../wiki/RedisService.RedisService)

#### Inherited from

[BaseService](../wiki/BaseService.BaseService).[on](../wiki/BaseService.BaseService#on)

#### Defined in

[src/services/BaseService.ts:18](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L18)
