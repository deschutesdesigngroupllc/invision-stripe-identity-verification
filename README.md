# Stripe Identity Verification

Stripe Identity Verification is an Invision Community application by Deschutes Design Group LLC that lets members verify their identity with [Stripe Identity](https://stripe.com/identity). A member starts a document verification session from the community; when Stripe reports the session as verified, the member is marked as verified, receives a notification, and a configurable verification icon is shown next to their name. Verified members can optionally be added to one or more member groups.

## Features

- Identity verification through Stripe Identity document verification sessions, started from the user bar.
- Webhook endpoint (`POST /stripeverification/webhook`) that processes Stripe's `identity.verification_session.verified` event and verifies the signature with your webhook secret.
- Verification icon shown in the user bar and on profile headers, with a configurable Font Awesome icon and color.
- Optional secondary groups that verified members are added to (and removed from when unverified).
- Moderator CP "Verifications" tab listing verification requests, with moderator permissions to control access.
- Member notifications and emails when a verification status changes.
- Optional Commerce integration: require an active Commerce subscription for a member's verified status to be shown.

## Requirements

- Invision Community 4 (the app uses the 4.x application and hook system).
- PHP 8.0 or later.
- A [Stripe](https://stripe.com) account with Stripe Identity enabled.
- A valid license key for this application from Deschutes Design Group LLC.
- Optional: Invision Community Commerce, for the subscription integration.

## Installation

1. Get the application from the Invision Community Marketplace or from Deschutes Design Group LLC.
2. In the AdminCP, go to **System > Site Features > Applications** and install the application's `.tar` file.

## Configuration

### Stripe and webhook setup

1. Create a Stripe account and enable Stripe Identity in the Stripe Dashboard.
2. In the AdminCP, go to **System > REST & OAuth > API Keys** and create a REST API key that has access to the Stripe Identity Verification webhook endpoint. Enabling logging for the key helps with debugging.
3. Build your webhook URL from the REST API reference for the endpoint and append your API key, for example: `https://your-community.com/api/stripeverification/webhook?key=xxxxx`.
4. In the Stripe Dashboard, go to **Developers > Webhooks**, add an endpoint with that URL, and listen only to the `identity.verification_session.verified` event.
5. Copy the webhook's signing secret, and your publishable and secret API keys from **Developers > API keys**.

### Application settings

In the AdminCP, go to **Stripe Verification > System > Settings**:

- **License Settings**: your application license key. The key is validated when you save it.
- **Stripe Settings**: Publishable Key, Secret Key, and Webhook Secret.
- **Icon Settings**: the Font Awesome icon class (default `fa fa-solid fa-circle-check`) and the icon color.
- **Verification Settings**: the group or groups that verified members are added to.
- **Commerce Settings** (shown only when Commerce is enabled): enable the Commerce integration and choose the subscription a member must hold for their verified status to be shown.
- **Debug Data**: read-only license status information for support. The sidebar also has actions to refresh or reset the license data.

After saving, members can start a verification from the verification icon in the user bar.

## Support

For support, visit [https://deschutesdesigngroup.com](https://deschutesdesigngroup.com).

## License

This is source-available software, free to use. You may install and run it on your own sites and contribute improvements back through issues and pull requests. You may not copy, redistribute, resell, or use any part of it in other works without written permission from Deschutes Design Group LLC. See [LICENSE.md](LICENSE.md) for the full terms.
