---
tech: saml
tags: [saml, node-saml, entra, azure-ad, authncontext, aadsts75011, sso]
severity: high
---
# node-saml requests an AuthnContext by default, and Entra rejects it with AADSTS75011

## PROBLEM
`@node-saml/node-saml` puts a `RequestedAuthnContext` (password over protected transport) in
every AuthnRequest unless told not to. Microsoft Entra ID then refuses users who signed in
another way (passwordless, authenticator, Windows Hello, a federated IdP) with
`AADSTS75011: Authentication method ... doesn't match requested authentication method`.

It looks like a per-user or Conditional Access problem: some users get in, others fail, and
the error appears on Microsoft's page, not in the service provider's logs.

## WRONG
```ts
const saml = new SAML({
  entryPoint, issuer, callbackUrl, idpCert,
  // RequestedAuthnContext defaults to PasswordProtectedTransport
});
```

## RIGHT
```ts
const saml = new SAML({
  entryPoint, issuer, callbackUrl, idpCert,
  disableRequestedAuthnContext: true, // let the IdP choose how the user authenticates
});
```

## NOTES
- Enforce MFA at the IdP (Conditional Access), not by requesting an AuthnContext from the SP.
- In Entra, the SAML signing certificate for a new enterprise app appears only after Basic
  SAML Configuration is saved; download it after that step.
