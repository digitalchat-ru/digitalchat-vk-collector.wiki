# Module: entities

## Table of contents

### Interfaces

- [AccountProfileInfo](../wiki/entities.AccountProfileInfo)
- [NewVkMessage](../wiki/entities.NewVkMessage)
- [NewVkMessageAttachment](../wiki/entities.NewVkMessageAttachment)
- [ShortChatInfo](../wiki/entities.ShortChatInfo)
- [VkUser](../wiki/entities.VkUser)

### Type Aliases

- [WebhookData](../wiki/entities#webhookdata)
- [WebhookPayload](../wiki/entities#webhookpayload)

## Type Aliases

### WebhookData

Ƭ **WebhookData**<`T`\>: `Object`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`WebhookTypeEnum`](../wiki/enums.WebhookTypeEnum) = [`WebhookTypeEnum`](../wiki/enums.WebhookTypeEnum) |

#### Type declaration

| Name | Type |
| :------ | :------ |
| `payload` | [`WebhookPayload`](../wiki/entities#webhookpayload)[`T`] |
| `type` | `T` |

#### Defined in

[src/entities/WebhookData.ts:17](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ace8430/src/entities/WebhookData.ts#L17)

___

### WebhookPayload

Ƭ **WebhookPayload**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `new_message` | { `chat`: [`ShortChatInfo`](../wiki/entities.ShortChatInfo) ; `message`: [`NewVkMessage`](../wiki/entities.NewVkMessage) ; `sender`: [`VkUser`](../wiki/entities.VkUser)  } |
| `new_message.chat` | [`ShortChatInfo`](../wiki/entities.ShortChatInfo) |
| `new_message.message` | [`NewVkMessage`](../wiki/entities.NewVkMessage) |
| `new_message.sender` | [`VkUser`](../wiki/entities.VkUser) |
| `profile_loaded` | { `phone`: `string`  } |
| `profile_loaded.phone` | `string` |

#### Defined in

[src/entities/WebhookData.ts:6](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ace8430/src/entities/WebhookData.ts#L6)
