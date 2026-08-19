## Домашнее задание к занятию «Безопасность в облачных провайдерах»

## Задание 1. Шифрование Object Storage (KMS) и статический сайт с HTTPS

### Файлы манифестов
- [main.tf](main.tf)
- [variables.tf](variables.tf)
- [providers.tf](providers.tf)

### Описание действий

**Часть 1. Шифрование бакета (Terraform):**
1. Создан симметричный ключ шифрования в сервисе KMS (`bucket-encryption-key`).
2. Создан бакет Object Storage (`dev-oll-encrypted`) с включенным шифрованием на стороне сервера (SSE) с использованием созданного KMS-ключа.
3. В зашифрованный бакет загружен тестовый объект (`avatar.jpg`).

<p align="center"> <img src="S/S1.png" width="900"/> <br> </p>
<p align="center"> <img src="S/S2.png" width="900"/> <br> <em>Рисунок 1 - Настройки бакета Object Storage: подтверждение включения шифрования на стороне сервера с использованием KMS-ключа</em> </p>
