# Class: default

[services/VkService](../wiki/services.VkService).default

## Hierarchy

- [`default`](../wiki/services.BaseService.default)<`VkServiceEvents`\>

  ↳ **`default`**

## Table of contents

### Constructors

- [constructor](../wiki/services.VkService.default#constructor)

### Properties

- [emitter](../wiki/services.VkService.default#emitter)
- [logger](../wiki/services.VkService.default#logger)
- [vk](../wiki/services.VkService.default#vk)
- [vkAuthService](../wiki/services.VkService.default#vkauthservice)

### Methods

- [emit](../wiki/services.VkService.default#emit)
- [gerUserById](../wiki/services.VkService.default#geruserbyid)
- [getConversationChatSettingsByPeerId](../wiki/services.VkService.default#getconversationchatsettingsbypeerid)
- [loadProfileInfo](../wiki/services.VkService.default#loadprofileinfo)
- [newMessageHandler](../wiki/services.VkService.default#newmessagehandler)
- [on](../wiki/services.VkService.default#on)
- [startPolling](../wiki/services.VkService.default#startpolling)

## Constructors

### constructor

• **new default**(`props`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`VkServiceProps`](../wiki/services.VkService.VkServiceProps) |

#### Overrides

[default](../wiki/services.BaseService.default).[constructor](../wiki/services.BaseService.default#constructor)

#### Defined in

[src/services/VkService.ts:27](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/VkService.ts#L27)

## Properties

### emitter

• **emitter**: `EventEmitter`

#### Inherited from

[default](../wiki/services.BaseService.default).[emitter](../wiki/services.BaseService.default#emitter)

#### Defined in

[src/services/BaseService.ts:16](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L16)

___

### logger

• **logger**: `Logger`

#### Inherited from

[default](../wiki/services.BaseService.default).[logger](../wiki/services.BaseService.default#logger)

#### Defined in

[src/services/BaseService.ts:15](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L15)

___

### vk

• **vk**: `VK`

#### Defined in

[src/services/VkService.ts:24](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/VkService.ts#L24)

___

### vkAuthService

• **vkAuthService**: [`default`](../wiki/services.VkAuthService.default)

#### Defined in

[src/services/VkService.ts:25](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/VkService.ts#L25)

## Methods

### emit

▸ **emit**<`U`\>(`event`, `listener`): [`default`](../wiki/services.VkService.default)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `U` | extends keyof `VkServiceEvents` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `U` |
| `listener` | `VkServiceEvents`[`U`] |

#### Returns

[`default`](../wiki/services.VkService.default)

#### Inherited from

[default](../wiki/services.BaseService.default).[emit](../wiki/services.BaseService.default#emit)

#### Defined in

[src/services/BaseService.ts:23](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L23)

___

### gerUserById

▸ **gerUserById**(`userId`): `Promise`<[`VkUser`](../wiki/entities.VkUser.VkUser)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `userId` | `number` |

#### Returns

`Promise`<[`VkUser`](../wiki/entities.VkUser.VkUser)\>

#### Defined in

[src/services/VkService.ts:86](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/VkService.ts#L86)

___

### getConversationChatSettingsByPeerId

▸ **getConversationChatSettingsByPeerId**(`peerId`, `chatId`): `Promise`<[`ShortChatInfo`](../wiki/entities.ShortChatInfo.ShortChatInfo)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `peerId` | `number` |
| `chatId` | `number` |

#### Returns

`Promise`<[`ShortChatInfo`](../wiki/entities.ShortChatInfo.ShortChatInfo)\>

#### Defined in

[src/services/VkService.ts:67](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/VkService.ts#L67)

___

### loadProfileInfo

▸ **loadProfileInfo**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Defined in

[src/services/VkService.ts:48](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/VkService.ts#L48)

___

### newMessageHandler

▸ **newMessageHandler**(`context`, `next`): `Promise`<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `context` | `MessageContext`<`ContextDefaultState`\> |
| `next` | `Function` |

#### Returns

`Promise`<`any`\>

#### Defined in

[src/services/VkService.ts:32](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/VkService.ts#L32)

___

### on

▸ **on**<`U`\>(`event`, `listener`): [`default`](../wiki/services.VkService.default)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `U` | extends keyof `VkServiceEvents` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `U` |
| `listener` | `VkServiceEvents`[`U`] |

#### Returns

[`default`](../wiki/services.VkService.default)

#### Inherited from

[default](../wiki/services.BaseService.default).[on](../wiki/services.BaseService.default#on)

#### Defined in

[src/services/BaseService.ts:18](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L18)

___

### startPolling

▸ **startPolling**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Defined in

[src/services/VkService.ts:53](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/VkService.ts#L53)
