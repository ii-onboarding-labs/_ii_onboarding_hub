После того как несколько изменений были завершены и заархивированы, папка openspec/specs/ представляет собой «источник истины» (source of truth) — сводный набор спецификаций, описывающих текущее, уже реализованное поведение вашего сервиса. \
В ней **НЕ** должно оставаться delta-спеков - они «растворяются» в основных спеках в момент архивации изменения.

**Структура папки specs:**
Спеки организуются по доменам (capabilities) — логическим областям вашего сервиса. \
Типичная структура после нескольких изменений выглядит так:
```
openspec/specs/
├── auth/
│   └── spec.md          # Текущее поведение аутентификации
├── payments/
│   └── spec.md          # Текущее поведение платежей
├── notifications/
│   └── spec.md          # Текущее поведение уведомлений
└── ui/
    └── spec.md          # Текущее поведение UI и темы
```

Для более крупных сервисов возможна иерархическая организация, например `platform/services/api/spec.md` или `_global/testing/spec.md` для сквозных требований. \
Глубина обычно рекомендуется в пределах 3–4 уровней.

**Что находится внутри spec.md**
Каждый файл spec.md — это поведенческий контракт, а не план реализации. Он состоит из:

- **Purpose** — краткое описание назначения домена простым языком.

- **Requirements** — список требований. Каждое требование формулируется с использованием RFC 2119-ключевых слов (MUST / SHALL / SHOULD / MAY), чтобы точно передать степень обязательности.

- **Сценарии** (#### Scenario: ...) — конкретные примеры в формате GIVEN / WHEN / THEN, иллюстрирующие поведение системы для каждого требования.

Пример содержимого `auth/spec.md` после того, как изменение с двухфакторной аутентификацией было заархивировано:
# Auth Specification

## Purpose
Authentication and session management for the application.

## Requirements

### Requirement: User Authentication
The system SHALL issue a JWT token upon successful login.

#### Scenario: Valid credentials
- GIVEN a user with valid credentials
- WHEN the user submits login form
- THEN a JWT token is returned

### Requirement: Session Expiration
The system MUST expire sessions after 30 minutes of inactivity.

#### Scenario: Idle timeout
- GIVEN an authenticated session
- WHEN 30 minutes pass without activity
- THEN the session is invalidated

### Requirement: Two-Factor Authentication
The system MUST support TOTP-based two-factor authentication.

#### Scenario: 2FA login
- GIVEN a user with 2FA enabled
- WHEN the user submits valid credentials
- THEN an OTP challenge is presented
