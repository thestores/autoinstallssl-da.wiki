# Certificate Statuses

![The certificate list](https://raw.githubusercontent.com/wiki/thestores/autoinstallssl-da/images/user-certificates-statuses.jpg)

| Status | Meaning | What to do |
|---|---|---|
| **In progress** | The certificate authority is checking the request. | Nothing. Open the certificate to see each step. |
| **Ready to install** | The certificate is issued and is installed at the next run. | Nothing. |
| **Active** | The certificate is installed and protects your website. | Nothing. |
| **Replacing** | A new certificate for the same order is on its way. The current one stays in place meanwhile. | Nothing. |
| **Renewing** | The token of your renewal order was added, and its certificate is on its way. | Nothing. |
| **Renew soon** | Your order ends soon. | Buy the next period and add the new token. See [Renewals](Renewals). |
| **Needs attention** | Something needs your action. | Open the certificate; the page says what is wrong and what to do. |
| **Needs your decision** | A new certificate for your order was issued somewhere else. | Choose on the certificate page. See [The Certificate Page](The-Certificate-Page). |
| **Managed elsewhere** | You chose to leave this certificate to another system. | Nothing. |
| **Replaced** | A newer order took over this website. | The entry can be removed. |
| **Not in use** | None of the certificate's names is a website of this account any more. | Remove it, or add the domain back. |
| **Order ended** | The order's period is over. The certificate works until it expires and is no longer replaced. | Renew. |
| **Ended** | The order was cancelled or the certificate expired. | Add a new token. |

## Needs your attention

The box at the top of the list names every certificate that needs you, with a link and a short reason. It is there whether an e-mail went out or not, and it is gone when all is well.
