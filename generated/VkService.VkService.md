# Class: VkService

[VkService](../wiki/VkService).VkService

## Hierarchy

- [`BaseService`](../wiki/BaseService.BaseService)<`VkServiceEvents`\>

  ↳ **`VkService`**

## Table of contents

### Constructors

- [constructor](../wiki/VkService.VkService#constructor)

### Properties

- [emitter](../wiki/VkService.VkService#emitter)
- [logger](../wiki/VkService.VkService#logger)
- [vk](../wiki/VkService.VkService#vk)
- [vkAuthService](../wiki/VkService.VkService#vkauthservice)

### Methods

- [emit](../wiki/VkService.VkService#emit)
- [gerUserById](../wiki/VkService.VkService#geruserbyid)
- [getConversationChatSettingsByPeerId](../wiki/VkService.VkService#getconversationchatsettingsbypeerid)
- [loadProfileInfo](../wiki/VkService.VkService#loadprofileinfo)
- [newMessageHandler](../wiki/VkService.VkService#newmessagehandler)
- [on](../wiki/VkService.VkService#on)
- [startPolling](../wiki/VkService.VkService#startpolling)

## Constructors

### constructor

• **new VkService**(`props`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`VkServiceProps`](../wiki/VkService.VkServiceProps) |

#### Overrides

[BaseService](../wiki/BaseService.BaseService).[constructor](../wiki/BaseService.BaseService#constructor)

#### Defined in

[src/services/VkService.ts:28](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/VkService.ts#L28)

## Properties

### emitter

• **emitter**: `EventEmitter`

#### Inherited from

[BaseService](../wiki/BaseService.BaseService).[emitter](../wiki/BaseService.BaseService#emitter)

#### Defined in

[src/services/BaseService.ts:16](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L16)

___

### logger

• **logger**: `Logger`

#### Inherited from

[BaseService](../wiki/BaseService.BaseService).[logger](../wiki/BaseService.BaseService#logger)

#### Defined in

[src/services/BaseService.ts:15](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L15)

___

### vk

• **vk**: `VK`

#### Defined in

[src/services/VkService.ts:25](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/VkService.ts#L25)

___

### vkAuthService

• **vkAuthService**: [`VkAuthService`](../wiki/VkAuthService.VkAuthService)

#### Defined in

[src/services/VkService.ts:26](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/VkService.ts#L26)

## Methods

### emit

▸ **emit**<`U`\>(`event`, `listener`): [`VkService`](../wiki/VkService.VkService)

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

[`VkService`](../wiki/VkService.VkService)

#### Inherited from

[BaseService](../wiki/BaseService.BaseService).[emit](../wiki/BaseService.BaseService#emit)

#### Defined in

[src/services/BaseService.ts:23](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L23)

___

### gerUserById

▸ **gerUserById**(`userId`): `Promise`<`VkUser`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `userId` | `number` |

#### Returns

`Promise`<`VkUser`\>

#### Defined in

[src/services/VkService.ts:87](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/VkService.ts#L87)

___

### getConversationChatSettingsByPeerId

▸ **getConversationChatSettingsByPeerId**(`peerId`, `chatId`): `Promise`<`ShortChatInfo`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `peerId` | `number` |
| `chatId` | `number` |

#### Returns

`Promise`<`ShortChatInfo`\>

#### Defined in

[src/services/VkService.ts:68](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/VkService.ts#L68)

___

### loadProfileInfo

▸ **loadProfileInfo**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Defined in

[src/services/VkService.ts:49](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/VkService.ts#L49)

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

[src/services/VkService.ts:33](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/VkService.ts#L33)

___

### on

▸ **on**<`U`\>(`event`, `listener`): [`VkService`](../wiki/VkService.VkService)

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

[`VkService`](../wiki/VkService.VkService)

#### Inherited from

[BaseService](../wiki/BaseService.BaseService).[on](../wiki/BaseService.BaseService#on)

#### Defined in

[src/services/BaseService.ts:18](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/BaseService.ts#L18)

___

### startPolling

▸ **startPolling**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Defined in

[src/services/VkService.ts:54](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ec08dc3/src/services/VkService.ts#L54)
