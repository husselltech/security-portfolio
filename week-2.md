# Investigating an OAuth Consent Phishing Attack in Microsoft Entra ID

## Scenario

A simulated identity compromise was discovered in the Mad Hat Labs Microsoft Entra ID environment. An employee account had been compromised through a phishing attack, and the attacker had used the account's existing application ownership privileges to modify a legacy application registration.

The investigation was conducted to reconstruct the attack, identify how the attacker escalated access, and determine how two interconnected application registrations could be used to establish persistent access and conduct an OAuth consent-phishing campaign.

The investigation focused on the legacy application `Mad-Hat-Legacy-Sync-Service` and a second application registration created by the attacker, `Mad-Hat-Labs-App`.

## Environment

Platform: Microsoft Azure / Microsoft Entra ID  
Tenant: Mad Hat Labs  
Services: App Registrations, Enterprise Applications, Microsoft Graph API, OAuth 2.0  
Tools: Azure Portal  
Access level: Reader access to directory applications  
Scope: Application registrations, service principals, API permissions, credentials, ownership assignments, and authentication configuration

## Investigation

### 1. Investigated the initial compromise

The investigation began with a compromised employee account. The attacker had phished an employee named Carl from Accounting and stolen his session token after he successfully completed multifactor authentication (MFA).

Because the stolen token contained an MFA-satisfied claim, the attacker could potentially reuse the authenticated session without having to complete MFA again. This allowed the attacker to bypass the normal authentication process and avoid triggering additional Conditional Access requirements.

The compromised employee also retained Owner privileges on the legacy application `Mad-Hat-Legacy-Sync-Service`. This was an important discovery because application ownership provides the ability to manage certain aspects of an application registration, including its credentials and configuration.

I opened the legacy application registration and navigated to Branding & properties. Under the Notes field, I found information documenting the initial entry method.

Finding: The attacker gained access through a compromised employee account that still held Owner privileges on a sensitive legacy application. This provided an indirect path to application-level privilege escalation.

Stage 1 Entry <img width="1717" height="872" alt="Screenshot1week2" src="https://github.com/user-attachments/assets/4ba7bfea-9503-425d-b6db-60fe4f238edc" />


### 2. Investigated application permissions and credential creation

Next, I examined the legacy application's API permissions to determine what level of access the application already possessed.

The application had Microsoft Graph application permissions with administrator consent, including:

- Directory.Read.All
- User.ReadWrite.All

These are significant permissions because they provide broad directory access and the ability to modify user information. Unlike delegated permissions, application permissions allow an application to access resources using its own identity rather than acting on behalf of a signed-in user.

I then opened Certificates & secrets and examined the Client secrets tab. The application contained a newly created client secret with an unusually distant expiration date, nearly a century in the future.

This was particularly concerning because the compromised employee's Owner privileges could be used to create credentials for the application. The attacker could then authenticate through the OAuth 2.0 Client Credentials flow as the application's service principal, gaining programmatic access to the application's existing permissions without needing to continue signing in as the compromised employee.

Finding: The legacy application possessed excessive Microsoft Graph application permissions, and the attacker had created a long-lived client secret that could be used to access those permissions programmatically.

Stage 2 Application Permissions and Client Secret <img width="1713" height="780" alt="Screenshot2week2" src="https://github.com/user-attachments/assets/51ecbbdf-dda3-4cf3-90c3-8ecaa8132e5d" />


### 3. Investigated the rogue application and ownership assignments

A single client secret would not necessarily provide permanent access. If the secret were discovered and revoked, the attacker could lose the ability to authenticate through that credential.

To establish another persistence mechanism, the attacker created a second application registration named `Mad-Hat-Labs-App`.

One important detail is that Microsoft Entra ID allows standard users to register applications by default unless this capability has been restricted by the organization. When a user creates an application registration, they are automatically assigned ownership of that application.

The attacker then added the rogue application's service principal to the Owners list of the original legacy application.

I opened the Owners blade on `Mad-Hat-Legacy-Sync-Service` and identified the unexpected service principal associated with `Mad-Hat-Labs-App`.

I also examined the rogue application's Branding & properties configuration to establish its relationship to the investigation.

This was particularly concerning because the rogue application could now maintain ownership of the legacy application independently of the original compromised employee account.

Finding: The attacker established an additional ownership relationship through a second application registration. This created an indirect administrative access path that would not necessarily be identified by reviewing traditional privileged directory roles such as Global Administrator.

Stage 3 Rogue Application Listed as Owner <img width="1713" height="818" alt="Screenshot3week2" src="https://github.com/user-attachments/assets/a52bd504-72a6-47c1-9e9b-b7617a10e6de" />


### 4. Investigated the exposed API scope

The attacker also established another persistence mechanism through the legacy application's Expose an API configuration.

This feature allows an application to expose custom API scopes that other applications can request through delegated OAuth permissions.

I opened the Expose an API blade on `Mad-Hat-Legacy-Sync-Service` and examined the Scopes defined by this API section.

I identified an unexpected custom scope that had been created by the attacker. This configuration allowed the legacy application to act as a secured backend resource that the rogue application could request access to.

This was significant because the attacker now had an additional way to establish access through the legacy application that did not depend exclusively on the original client secret.

Finding: The attacker had created a custom API scope on the legacy application, providing the rogue application with an additional avenue for requesting delegated access.

Stage 4 Custom API Scope <img width="1712" height="781" alt="Screenshot4week2" src="https://github.com/user-attachments/assets/5ef70d33-78da-4346-ad85-ad644a91dbd4" />


### 5. Investigated the rogue application's redirect URI and OAuth consent attack

The final stage of the investigation involved examining how the attacker intended to collect authorization codes and obtain access through the rogue application.

I opened the Authentication blade on `Mad-Hat-Labs-App` and reviewed its configured redirect URIs.

One of the configured redirect URIs pointed to attacker-controlled infrastructure rather than a legitimate corporate application endpoint.

The attacker could combine three components to construct an OAuth authorization request:

- The rogue application's client ID.
- The attacker-controlled redirect URI.
- The custom API scope exposed by the legacy application.

When a victim who was already authenticated to their corporate Microsoft environment clicked the phishing link, they could be presented with an OAuth consent prompt.

If the victim approved the request, Microsoft Entra ID would issue an authorization code and send it to the configured redirect URI. The rogue application's backend could then exchange that authorization code for a delegated access token.

This is an example of a confused deputy attack. The legacy application is a trusted service with elevated capabilities, but the attacker manipulates the relationship between the applications to get the trusted service to process requests it should not have authorized.

One important distinction is that the delegated token does not automatically inherit the legacy application's Microsoft Graph application permissions. Instead, the attacker could potentially interact with the legacy application's backend functionality through the exposed API, depending on how that application processes and authorizes requests.

Finding: The rogue application contained an attacker-controlled redirect URI that, combined with the custom API scope, provided the mechanism for conducting OAuth consent phishing and collecting authorization codes.

Stage 5 Rogue Application Redirect URI <img width="1710" height="801" alt="Screenshot5week2" src="https://github.com/user-attachments/assets/07354334-b33c-46d7-9165-750cd3d38f5a" />


### 6. Connected the evidence

At this point, the investigation produced a consistent chain of evidence:

A legitimate employee account was compromised through phishing.

The compromised employee still had Owner privileges on a legacy application.

The legacy application possessed excessive Microsoft Graph application permissions.

The attacker created a long-lived client secret to authenticate as the application's service principal.

A second application registration was created and its service principal was added to the legacy application's Owners list.

The attacker created a custom API scope through the legacy application's Expose an API configuration.

The rogue application contained an attacker-controlled redirect URI that could be used to collect authorization codes through an OAuth consent-phishing campaign.

The investigation therefore did not simply identify a suspicious application registration. It reconstructed how an attacker could exploit the relationship between two applications to establish multiple paths to persistent access.

## Why this attack matters

One of the most important lessons from this investigation was understanding why OAuth consent phishing can be more effective than simply stealing credentials and attempting another conventional login.

Traditional credential phishing generally requires an attacker to authenticate from their own environment. This can trigger Conditional Access policies involving:

- Compliant or managed device requirements.
- Geographic and network restrictions.
- Multifactor authentication requirements.
- Risk-based sign-in policies.

OAuth consent phishing takes a different approach. Rather than attempting to authenticate independently, the attacker exploits a victim who is already authenticated on a trusted corporate device.

When the victim approves the application consent request, an OAuth permission grant is established.

This creates an important incident response problem:

- Changing the compromised user's password does not automatically remove the OAuth permission grant.
- Revoking the user's sign-in sessions does not automatically remove the grant.
- Enforcing MFA does not automatically remove the grant.

This means conventional incident containment measures may leave the underlying application authorization in place. The permission grant must be explicitly identified and revoked.

## What broke / what surprised me

What surprised me most was how much access an attacker could establish without needing a traditional privileged directory role.

Application ownership is something that could easily be overlooked during a standard review of administrative accounts. Someone might audit Global Administrators and other privileged roles and conclude that the tenant is properly secured, while overlooking a service principal that effectively has administrative control over another application.

I also found it interesting that standard users can register applications by default unless the organization changes that setting.

The other major takeaway was that rotating a compromised password or client secret is not necessarily enough to contain an identity-based attack. The attacker can establish additional persistence through application ownership, exposed API scopes, and OAuth permission grants.

## Findings and recommendations

**Findings:**

- An employee account was compromised through phishing and session token theft.
- The compromised employee retained Owner privileges on a sensitive legacy application.
- The legacy application possessed excessive Microsoft Graph application permissions, including Directory.Read.All and User.ReadWrite.All.
- An unusually long-lived client secret had been created on the legacy application.
- A second application registration had been created, and its service principal was added to the legacy application's Owners list.
- An unauthorized custom API scope had been created through Expose an API.
- The rogue application contained an attacker-controlled redirect URI that could be used for OAuth consent phishing.

**Recommendations:**

1. Revoke unauthorized client secrets and investigate other credentials associated with the affected applications.
2. Remove the rogue service principal from the legacy application's Owners list.
3. Delete the unauthorized custom API scope.
4. Explicitly identify and revoke unauthorized OAuth2PermissionGrant objects. Password resets and session revocation alone will not remove these grants.
5. Remove attacker-controlled redirect URIs from the rogue application's authentication configuration.
6. Review and reduce Microsoft Graph application permissions using least-privilege principles.
7. Restrict default application registration privileges for standard users.
8. Audit application Owners lists across the tenant, including unexpected service principals.
9. Implement monitoring and alerts for new client secrets, ownership changes, redirect URI modifications, exposed API scope changes, and new application permission grants.

## What I learned

Learned how Microsoft Entra ID application registrations and service principals work together, particularly how application ownership and API permissions can create indirect paths to elevated access.

Learned the difference between application permissions and delegated permissions, and how the OAuth 2.0 Client Credentials flow differs from an authorization code flow.

Learned how the Expose an API configuration allows applications to publish custom scopes that other applications can request.

I also gained a better understanding of OAuth consent phishing, Conditional Access limitations, and why OAuth permission grants must be explicitly revoked during incident response.

As someone continuing to develop my cloud administration and security skills, I found that following the attack through each application registration blade made the investigation much easier to understand.

What I'd do differently: I would pay closer attention to application ownership and service principal relationships earlier in the investigation. These relationships can provide an indirect path to significant privileges without appearing in traditional directory role assignments.

This investigation helped me understand that identity security extends beyond user accounts and passwords. Application registrations, service principals, API permissions, credentials, and OAuth grants are all critical parts of an organization's security perimeter.
