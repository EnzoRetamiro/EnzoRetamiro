[![Enzo Retamiro — Systems, networks and automation](assets/header.svg)](https://retamiro.com/)

I work in IT support and manage hosting, DNS and deployments for small businesses at [Marl Works](https://marl.works/). I build tools in Go and Python to catch problems that are easy to miss in a routine check.

I’m looking for infrastructure and cloud operations roles in Europe. I speak English, Spanish and Portuguese.

[Portfolio](https://retamiro.com/) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/enzo-ryan/) &nbsp;·&nbsp; [Contact](https://retamiro.com/#contact)

## Infrastructure projects

### [ReVault](https://github.com/EnzoRetamiro/revault) &nbsp; [![Daily restore drill](https://github.com/EnzoRetamiro/revault/actions/workflows/daily-restore.yml/badge.svg)](https://github.com/EnzoRetamiro/revault/actions/workflows/daily-restore.yml)

I built ReVault in Go to practise restoring PostgreSQL backups in Docker. In one test, I added a cent to an order total and its payment. The amounts still matched. Adding up the items in the order caught the error.

Every morning, [GitHub Actions](https://github.com/EnzoRetamiro/revault/actions/workflows/daily-restore.yml) runs that test on two backups of the same 1,000 sample orders. Both must restore successfully. The original must pass all 16 SQL checks, and only the order total check should fail on the altered copy.

[Try the one-cent failure](https://github.com/EnzoRetamiro/revault#run-both-drills) &nbsp;·&nbsp; [11 recovery scenarios](https://github.com/EnzoRetamiro/revault/blob/main/docs/testing.md#scenario-matrix) &nbsp;·&nbsp; [Benchmark with one million orders](https://github.com/EnzoRetamiro/revault/blob/main/docs/benchmarks.md)

### [Site Preflight](https://github.com/EnzoRetamiro/site-preflight) &nbsp; [![Tests](https://github.com/EnzoRetamiro/site-preflight/actions/workflows/tests.yml/badge.svg)](https://github.com/EnzoRetamiro/site-preflight/actions/workflows/tests.yml)

An image called `Logo.svg` can load as `logo.svg` on Windows and disappear after a Linux deployment. I built this offline Python tool to flag case mismatches, broken local links and missing page metadata. It points to the file and line to fix.

[Quick start](https://github.com/EnzoRetamiro/site-preflight#try-it-locally) &nbsp;·&nbsp; [Source](https://github.com/EnzoRetamiro/site-preflight/blob/main/preflight.py) &nbsp;·&nbsp; [Test cases](https://github.com/EnzoRetamiro/site-preflight/blob/main/test_preflight.py)

## Other work

| Project | What I built |
| --- | --- |
| [Marl Works](https://marl.works/) | A Python build that turns shared templates into a multilingual site and checks links and search metadata before deployment. |
| [Artes BK](https://artesbk.es/) | A quote calculator for an events business in Galicia. Customers choose services, see the price and send their selection via WhatsApp. |
| [Shift calculator](https://retamiro.com/#shift) | An offline Android app using React Native, TypeScript and SQLite. The browser demo shows how it handles overnight shifts and breaks. |
