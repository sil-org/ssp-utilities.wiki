There are several ways to limit which **IdP's** can be used for authentication by a certain **SP**.  (These are provided by `Utils.php::isIdpValidForSp` which is called by the `DiscoUtils.php::getIdpsForSp` method.)

1. If an **IDP's** entry in the `saml20-idp-remote.php` file includes a `'forSps'` entry (as an array), then only the **SP's** which have an **entity id** listed in that array will be permissible.

2. If an **IDP's** entry in the `saml20-idp-remote.php` file includes an `'excludeByDefault'` entry set to `True`, then only the **SP's** which include the **IdP's entity id** in their `'IDPList'` entry will be permissible.

3. If an **SP's** entry in the `saml20-sp-remote.php` file includes an `'IDPList'` entry (as an array), then only the **IdP's** which have an **entity id** listed in that array will be permissible.



