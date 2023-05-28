# Class: VkService

[services](../wiki/services).VkService

## Hierarchy

- [`BaseService`](../wiki/services.BaseService)<[`VkServiceEvents`](../wiki/services#vkserviceevents)\>

  ↳ **`VkService`**

## Table of contents

### Constructors

- [constructor](../wiki/services.VkService#constructor)

### Properties

- [emitter](../wiki/services.VkService#emitter)
- [logger](../wiki/services.VkService#logger)
- [vk](../wiki/services.VkService#vk)
- [vkAuthService](../wiki/services.VkService#vkauthservice)

### Methods

- [emit](../wiki/services.VkService#emit)
- [gerUserById](../wiki/services.VkService#geruserbyid)
- [getConversationChatSettingsByPeerId](../wiki/services.VkService#getconversationchatsettingsbypeerid)
- [loadProfileInfo](../wiki/services.VkService#loadprofileinfo)
- [newMessageHandler](../wiki/services.VkService#newmessagehandler)
- [on](../wiki/services.VkService#on)
- [startPolling](../wiki/services.VkService#startpolling)

## Constructors

### constructor

• **new VkService**(`props`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `props` | [`VkServiceProps`](../wiki/services.VkServiceProps) |

#### Overrides

[BaseService](../wiki/services.BaseService).[constructor](../wiki/services.BaseService#constructor)

#### Defined in

[src/services/VkService.ts:28](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ace8430/src/services/VkService.ts#L28)

## Properties

### emitter

• **emitter**: `EventEmitter`

#### Inherited from

[BaseService](../wiki/services.BaseService).[emitter](../wiki/services.BaseService#emitter)

#### Defined in

[src/services/BaseService.ts:16](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ace8430/src/services/BaseService.ts#L16)

___

### logger

• **logger**: `Logger`

#### Inherited from

[BaseService](../wiki/services.BaseService).[logger](../wiki/services.BaseService#logger)

#### Defined in

[src/services/BaseService.ts:15](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ace8430/src/services/BaseService.ts#L15)

___

### vk

• **vk**: `VK`

#### Defined in

[src/services/VkService.ts:25](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ace8430/src/services/VkService.ts#L25)

___

### vkAuthService

• **vkAuthService**: [`VkAuthService`](../wiki/services.VkAuthService)

#### Defined in

[src/services/VkService.ts:26](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ace8430/src/services/VkService.ts#L26)

## Methods

### emit

▸ **emit**<`U`\>(`event`, `listener`): [`VkService`](../wiki/services.VkService)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `U` | extends keyof [`VkServiceEvents`](../wiki/services#vkserviceevents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `U` |
| `listener` | [`VkServiceEvents`](../wiki/services#vkserviceevents)[`U`] |

#### Returns

[`VkService`](../wiki/services.VkService)

#### Inherited from

[BaseService](../wiki/services.BaseService).[emit](../wiki/services.BaseService#emit)

#### Defined in

[src/services/BaseService.ts:23](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ace8430/src/services/BaseService.ts#L23)

___

### gerUserById

▸ **gerUserById**(`userId`): `Promise`<[`VkUser`](../wiki/entities.VkUser)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `userId` | `number` |

#### Returns

`Promise`<[`VkUser`](../wiki/entities.VkUser)\>

#### Defined in

[src/services/VkService.ts:87](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ace8430/src/services/VkService.ts#L87)

___

### getConversationChatSettingsByPeerId

▸ **getConversationChatSettingsByPeerId**(`peerId`, `chatId`): `Promise`<[`ShortChatInfo`](../wiki/entities.ShortChatInfo)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `peerId` | `number` |
| `chatId` | `number` |

#### Returns

`Promise`<[`ShortChatInfo`](../wiki/entities.ShortChatInfo)\>

#### Defined in

[src/services/VkService.ts:68](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ace8430/src/services/VkService.ts#L68)

___

### loadProfileInfo

▸ **loadProfileInfo**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Defined in

[src/services/VkService.ts:49](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ace8430/src/services/VkService.ts#L49)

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

[src/services/VkService.ts:33](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ace8430/src/services/VkService.ts#L33)

___

### on

▸ **on**<`U`\>(`event`, `listener`): [`VkService`](../wiki/services.VkService)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `U` | extends keyof [`VkServiceEvents`](../wiki/services#vkserviceevents) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | `U` |
| `listener` | [`VkServiceEvents`](../wiki/services#vkserviceevents)[`U`] |

#### Returns

[`VkService`](../wiki/services.VkService)

#### Inherited from

[BaseService](../wiki/services.BaseService).[on](../wiki/services.BaseService#on)

#### Defined in

[src/services/BaseService.ts:18](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ace8430/src/services/BaseService.ts#L18)

___

### startPolling

▸ **startPolling**(): `Promise`<`void`\>

#### Returns

`Promise`<`void`\>

#### Defined in

[src/services/VkService.ts:54](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ace8430/src/services/VkService.ts#L54)
