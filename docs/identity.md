# Identity Management

## Overview

The `identity` module provides identity lifecycle and authentication services for the operator. It supports SSO providers, federation across realms, multi-factor authentication, session management, access control, and identity auditing. `IdentityManagementSystem` composes these services and exposes provider registration and SSO authentication. The supporting store keeps identity contexts, while access policies evaluate requests using principals, actions, resources, and conditions. Configuration is supplied through `IdentitySystemConfig` and per-service configuration types.

## Main types and functions

- `IdentityManagementSystem` composes provider, federation, MFA, session, store, access-control, and audit services.
- `IdentitySystemConfig` configures the identity system and its component services.
- `IdentityProvider` defines the provider interface; `ProviderConfig`, `UserInfo`, and `OidcProvider` describe provider setup and user data.
- `Identity`, `IdentityId`, `IdentityStatus`, and `IdentityAttributes` represent identities and their state and attributes.
- `IdentityContext`, `IdentityEvent`, and `IdentityEventType` represent stored context and identity lifecycle events.
- `IdentityStore` and `IdentityStoreConfig` provide storage and its configuration.
- `AccessControlEngine` evaluates `AccessRequest` values against policies and returns an `AccessDecision`.
- `AccessControlConfig`, `AccessPolicy`, and `AccessRule` define access-control configuration and policy rules.
- `RuleEffect`, `Principal`, `Condition`, and `ConditionOperator` describe rule outcomes, subjects, and matching conditions.
- `FederationManager`, `FederationConfig`, `TrustedRealm`, `FederatedIdentity`, and `FederationTrust` manage cross-realm identity trust.
- `MfaEngine`, `MfaConfig`, `MfaMethod`, `MfaChallenge`, and `MfaCredential` implement MFA challenges and credentials.
- `SessionManager`, `SessionConfig`, and `Session` manage authenticated sessions.
- `IdentityAuditLog`, `AuditConfig`, and `IdentityAuditEvent` record identity and authentication activity.
- `IdentityManagementSystem::new` constructs the configured services asynchronously.
- `IdentityManagementSystem::register_provider` adds an identity provider.
- `IdentityManagementSystem::authenticate_sso` validates a provider token and records the authentication event.

## Operator usage

The module is exported from the crate as `identity`. `IdentityManagementSystem` is the composition point for consumers that need authentication and identity services; the module source does not wire it into a Kubernetes reconcile loop. Its service accessors expose federation, MFA, sessions, storage, access control, and audit components.
