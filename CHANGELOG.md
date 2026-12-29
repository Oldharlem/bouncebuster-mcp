# Changelog

## 1.1.0

- The mailbox check can go through your own SOCKS5 proxy, for networks that block port 25. Optional and off by default. See [Port 25 blocked?](README.md#port-25-blocked-use-a-proxy) for the setup.
- New tool `proxy_status`: tests that proxy, or explains how to set one up. It never returns the address or the login.
- `mailbox_check` can have the status `proxy_failed`, and then says what is wrong. The server never connects without the proxy instead.

## 1.0.3

- The current BounceBuster logo. The Claude Desktop extension still had the old one.
- The server sends its logo along, for clients that show one next to the server name.

## 1.0.2

- Rows with the address in the wrong column could still be removed when they were a tenth of the list or more. In a list of ten contacts, one row is enough. The server now stops and names them.
- Messages that name a row say that row 1 is the first row of the file, so an assistant points to the right line.
- A column called "email" is recognized when fewer than half of its cells hold an address.

## 1.0.1

- An address in the wrong column of an Excel file is found too. 1.0.0 removed such a row without a word.
- A second list further down the file is recognized when it has a column with social media handles.
- The server names all the misplaced rows it finds, up to 200 groups of them. It used to stop at ten rows.
- Addresses the mailbox check skipped because port 25 is blocked are counted as `not_checked`, no longer as `unclear`.

## 1.0.0

First release.
