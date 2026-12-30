# MTA-STS policy of lufox.de

The file [`.well-known/mta-sts.txt`](.well-known/mta-sts.txt) names the mail servers of `lufox.de`. With MTA-STS ([RFC 8461](https://www.rfc-editor.org/rfc/rfc8461)), a mail server that sends to `lufox.de` reads this file. It learns which servers receive our mail and that they have a valid TLS certificate.

The policy has the mode `testing`: the sender delivers in any case and reports a failure.

GitHub Pages publishes the branch `main` at <https://mta-sts.lufox.de/.well-known/mta-sts.txt>. The file `CNAME` holds the domain. The empty file `.nojekyll` is necessary, because without it GitHub Pages leaves out the folder `.well-known`.

## Change the mail servers

The file and the MX records of `lufox.de` belong together. Our monitoring compares both with one list of the mail servers and warns our IT when one of them differs.

1. Add a new mail server to the file and to the list in the monitoring.
2. Change the `id` in the TXT record `_mta-sts.lufox.de`, so that senders read the file again.
3. Wait until the TTL of the TXT record is over. Then change the MX records.

To remove a mail server, change the MX records first and the file last.

## Remove this repository

Senders keep the policy for the time in `max_age`, here 7 days. So the order is:

1. Set `mode: none` in the file, and change the `id` in the TXT record `_mta-sts.lufox.de`.
2. Wait 7 days.
3. Remove the DNS records `_mta-sts.lufox.de` and `mta-sts.lufox.de`.
4. Remove the repository last. When the DNS record points to GitHub Pages and the repository is gone, somebody else can use the name for a site.

## License

[MIT](LICENSE)
