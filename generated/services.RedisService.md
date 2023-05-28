# Class: RedisService

[services](../wiki/services).RedisService

## Hierarchy

- [`BaseService`](../wiki/services.BaseService)

  ↳ **`RedisService`**

## Table of contents

### Constructors

- [constructor](../wiki/services.RedisService#constructor)

### Properties

- [client](../wiki/services.RedisService#client)
- [emitter](../wiki/services.RedisService#emitter)
- [globalPrefix](../wiki/services.RedisService#globalprefix)
- [logger](../wiki/services.RedisService#logger)

### Methods

- [connect](../wiki/services.RedisService#connect)
- [emit](../wiki/services.RedisService#emit)
- [key](../wiki/services.RedisService#key)
- [on](../wiki/services.RedisService#on)

## Constructors

### constructor

• **new RedisService**(`props`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`RedisServiceServiceProps`](../wiki/services.RedisServiceServiceProps) |

#### Overrides

[BaseService](../wiki/services.BaseService).[constructor](../wiki/services.BaseService#constructor)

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

[BaseService](../wiki/services.BaseService).[emitter](../wiki/services.BaseService#emitter)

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

[BaseService](../wiki/services.BaseService).[logger](../wiki/services.BaseService#logger)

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

▸ **emit**<`U`\>(`event`, `listener`): [`RedisService`](../wiki/services.RedisService)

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

[`RedisService`](../wiki/services.RedisService)

#### Inherited from

[BaseService](../wiki/services.BaseService).[emit](../wiki/services.BaseService#emit)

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

▸ **on**<`U`\>(`event`, `listener`): [`RedisService`](../wiki/services.RedisService)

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

[`RedisService`](../wiki/services.RedisService)

#### Inherited from

[BaseService](../wiki/services.BaseService).[on](../wiki/services.BaseService#on)

#### Defined in

[src/services/BaseService.ts:18](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L18)
