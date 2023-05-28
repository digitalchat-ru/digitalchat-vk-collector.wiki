# Module: services

## Table of contents

### Classes

- [AbstractService](../wiki/services.AbstractService)
- [BaseService](../wiki/services.BaseService)
- [ProcessingCacheService](../wiki/services.ProcessingCacheService)
- [ProcessingService](../wiki/services.ProcessingService)
- [RedisService](../wiki/services.RedisService)
- [VkAuthService](../wiki/services.VkAuthService)
- [VkService](../wiki/services.VkService)

### Interfaces

- [BaseServiceProps](../wiki/services.BaseServiceProps)
- [ProcessingCacheServiceProps](../wiki/services.ProcessingCacheServiceProps)
- [ProcessingServiceProps](../wiki/services.ProcessingServiceProps)
- [RedisServiceServiceProps](../wiki/services.RedisServiceServiceProps)
- [VkAuthServiceProps](../wiki/services.VkAuthServiceProps)
- [VkServiceProps](../wiki/services.VkServiceProps)

### Type Aliases

- [VkCredentials](../wiki/services#vkcredentials)
- [VkServiceEvents](../wiki/services#vkserviceevents)

## Type Aliases

### VkCredentials

Ƭ **VkCredentials**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `login` | `string` |
| `password` | `string` |

#### Defined in

[src/services/VkAuthService.ts:9](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ace8430/src/services/VkAuthService.ts#L9)

___

### VkServiceEvents

Ƭ **VkServiceEvents**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `accountProfileInfo` | (`profileInfo`: [`AccountProfileInfo`](../wiki/entities.AccountProfileInfo)) => `void` |
| `newMessage` | (`message`: [`NewVkMessage`](../wiki/entities.NewVkMessage)) => `void` |

#### Defined in

[src/services/VkService.ts:17](https://github.com/digitalchat-ru/digitalchat-vk-collector/blob/ace8430/src/services/VkService.ts#L17)
