# MWB · Community Site Directory

**An optional, community-maintained directory for users of Du Liang Heng (MWB).**

[简体中文](README.md) · [English](README.en.md) · [Bilingual page (click to switch)](https://zzyzzy2357.github.io/MWB-Sites/) · [MWB application](https://github.com/zzyzzy2357/MWB)

## What this repository is

This repository maintains a JSON directory that MWB users may choose to fetch, so they do not have to enter every public site address manually. It is an **optional subscription source**, not a site list bundled with the application. You may add sites yourself without subscribing. Inclusion means only that a community member submitted an entry and it passed basic format and duplicate checks; it is not an endorsement or a guarantee of price accuracy, availability, service quality, financial safety, or compliance.

## Subscribe

In MWB, select “Fetch public site directory” and confirm the recommended source, or enter either URL in Settings:

    https://raw.githubusercontent.com/zzyzzy2357/MWB-Sites/main/sites.json

    https://cdn.jsdelivr.net/gh/zzyzzy2357/MWB-Sites@main/sites.json

The second address uses a CDN cache, so updates may appear with a delay. You may also fork this repository, maintain your own directory, and enter its JSON URL in MWB.

## What the directory contains

Each entry contains only basic public endpoint information used to describe a site and its adapter settings, such as its name, address, API type, recharge ratio, and an optional note. Example:

    {
      "name": "Example API",
      "baseUrl": "https://api.example.com",
      "kind": "NewApi",
      "rechargeRate": 1,
      "note": "Optional note"
    }

The directory **does not need and must not contain** accounts, passwords, cookies, access tokens, API keys, account balances, personal favorites, or other sign-in credentials. Never submit such information.

## Submit a site

1. In MWB, choose “Share to public site directory” from a site card and review the submission; or
2. Fill out the [GitHub site submission form](https://github.com/zzyzzy2357/MWB-Sites/issues/new/choose) with the name, address, and necessary public information. You may also propose a correction through a Pull Request.

The repository automation reads only allowed fields, checks URL syntax and the hostname, and skips duplicate normalized addresses. If validation passes, it updates <code>sites.json</code> and posts the result on the Issue. This is an automated format and deduplication check—not a human security review, price verification, or availability monitor. Report invalid, unavailable, misleading, or inappropriate entries through an Issue so a maintainer can verify and correct or remove them. Do not submit unrelated domains, illegal content, or personal information.

## Report a problem or request removal

Open an [Issue](https://github.com/zzyzzy2357/MWB-Sites/issues) with the domain and a brief reason. If known, say whether the entry is unavailable, duplicated, unrelated, or incorrect. You can also propose a change through a Pull Request. Never post account details, passwords, keys, or cookies in public discussions.

## Data license and safety

Public site-directory information is offered under CC0 to make reuse by individuals and software projects easier. Contributors are responsible for having the right to share the public information they submit. Assess each site yourself before importing; check its terms and test with a small amount before recharging or using it. Neither MWB nor this directory hosts relay services, processes payments, or endorses any listed site.

## Support the project

The directory and MWB are free to use. If you would like to support ongoing maintenance, see the “Support the project” section in the [MWB project description](https://github.com/zzyzzy2357/MWB/blob/main/README.en.md#support-the-project). Contributions are voluntary and do not affect access.

---

## 简体中文

完整中文说明见 [README.md](README.md)，也可以打开[中英双语切换页](https://zzyzzy2357.github.io/MWB-Sites/)。
