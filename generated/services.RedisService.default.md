# Class: default

[services/RedisService](../wiki/services.RedisService).default

## Hierarchy

- [`default`](../wiki/services.BaseService.default)

  ↳ **`default`**

## Table of contents

### Constructors

- [constructor](../wiki/services.RedisService.default#constructor)

### Properties

- [client](../wiki/services.RedisService.default#client)
- [emitter](../wiki/services.RedisService.default#emitter)
- [globalPrefix](../wiki/services.RedisService.default#globalprefix)
- [logger](../wiki/services.RedisService.default#logger)

### Methods

- [connect](../wiki/services.RedisService.default#connect)
- [emit](../wiki/services.RedisService.default#emit)
- [key](../wiki/services.RedisService.default#key)
- [on](../wiki/services.RedisService.default#on)

## Constructors

### constructor

• **new default**(`props`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`RedisServiceServiceProps`](../wiki/services.RedisService.RedisServiceServiceProps) |

#### Overrides

[default](../wiki/services.BaseService.default).[constructor](../wiki/services.BaseService.default#constructor)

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

[default](../wiki/services.BaseService.default).[emitter](../wiki/services.BaseService.default#emitter)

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

[default](../wiki/services.BaseService.default).[logger](../wiki/services.BaseService.default#logger)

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

▸ **emit**<`U`\>(`event`, `listener`): [`default`](../wiki/services.RedisService.default)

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

[`default`](../wiki/services.RedisService.default)

#### Inherited from

[default](../wiki/services.BaseService.default).[emit](../wiki/services.BaseService.default#emit)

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

▸ **on**<`U`\>(`event`, `listener`): [`default`](../wiki/services.RedisService.default)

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

[`default`](../wiki/services.RedisService.default)

#### Inherited from

[default](../wiki/services.BaseService.default).[on](../wiki/services.BaseService.default#on)

#### Defined in

[src/services/BaseService.ts:18](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L18)
