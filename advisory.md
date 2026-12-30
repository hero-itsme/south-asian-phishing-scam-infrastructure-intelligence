# Advisory: Phishing and scam activity affecting India and South Asia

**TLP:CLEAR** | 30 December 2026 | Overall confidence: Moderate

## Summary
South Asia faces two separate phishing problems: mass financial fraud, mostly against mobile users, and targeted espionage against governments and militaries. The sources reviewed show no shared operators or infrastructure between them.

## Who is affected
- Mobile and online payment users in India.
- Government, defence and other sectors in South Asia targeted by espionage actors.
- Banks, toll, booking, technology and crypto brands being impersonated.

## What to watch for
- Android APKs sent or advertised outside official app stores.
- Search ads or top results offering FASTag "Annual Pass" or pilgrim bookings.
- SMS claiming a lost iPhone has been found.
- "Crypto asset verification" requests during P2P trades.
- ZIP files posing as statements or notices, followed by urgent "CEO" transfer orders.
- Device-code sign-in prompts you did not start.
- Cloned government webmail pages.

## Actions
**Organisations**
- Block APK sideloading on managed phones.
- Restrict device-code sign-in, disable legacy authentication, and give privileged users FIDO2 keys or passkeys. Revoke sessions during response.
- Confirm new payees and urgent transfers by call-back, using records held outside the possibly compromised system.
- Block unknown executables from user folders, patch WinRAR and Office, and review linked WhatsApp devices.
- Report applicable incidents to CERT-In (incident@cert-in.org.in) within six hours.

**Brands, banks and service operators**
- Monitor search ads and results for your name and request takedowns.
- Publish your official channels.

**Individuals**
- Install apps only from official stores, refuse Accessibility access to unknown apps and keep Play Protect on.
- On an infected Android phone, restart in Safe Mode and uninstall. If blocked, restore the default home app, turn off the app's Accessibility access, deactivate device admin, then remove it. If it remains or returns, back up data and factory reset.
- For a lost iPhone, keep Find My on, use icloud.com/find directly, block the phone on the CEIR portal and never enter an OTP from an SMS link. Do not remove the device from your Apple ID without verification.
- For an exposed wallet, disconnect dApps, revoke token approvals, move remaining funds to a new wallet and never share the seed phrase.
- Report fraud in India on **1930** or cybercrime.gov.in.

## Indicators of compromise
Copied from publisher or supplied advisory text and **not tested against telemetry**. Defanged. Check age and reputation before blocking.

### Trust Wallet drainer sites (I4C TAU/ADV/013, April 2026)
```
testwallet[.]site
beptest[.]org
bep20test[.]com
```

### Microsoft 365 campaigns (CERT-In CIAD-2026-0037)
```
103[.]175[.]2[.]136
43[.]131[.]17[.]95
43[.]162[.]111[.]16
74[.]207[.]198[.]135
15[.]220[.]152[.]93
92[.]62[.]121[.]150
198[.]163[.]193[.]188
188[.]72[.]57[.]108
109[.]204[.]52[.]69
146[.]70[.]186[.]124
109[.]204[.]52[.]72
quicktrustdesign[.]de
16tk83yw5r[.]quicktrustdesign[.]de/l/grKqBn91WrY
77adc307f5eb745b5da1d641e573a2eedcdb091c3534fdd3871d2f023cee1a25
ee8c5315e473bf2d969b56484f60f5c0487218487c9fae08b630afd330d0b9c6
Email subject: Remittance
```

### email.gov.in phishing (CERT-In CICA-2020-2788, historical)
```
loveindiamail[.]000webhostapp[.]com
email-gov[.]in/indexi[.]php
safebrowsingindia[.]000webhostapp[.]com/secure.html
emalegovin[.]000webhostapp[.]com/secure.html
email[.]gov[.]in[.]mailgovin[.]com
```

### SloppyLemming, 2023–24 (Cloudflare, selected, historical)
```
mail-na-gov-pk[.]na-gov-pk[.]workers[.]dev
mail-islamabadpolice-gov-pk[.]ntc-telecommunication-safecity[.]workers[.]dev
storage-e13[.]sharepoint-e13[.]workers[.]dev
zoom[.]osutuga7[.]workers[.]dev
pitb[.]gov-pkgov[.]workers[.]dev
mailpitb-securedocs[.]zapto[.]org
pitb[.]zapto[.]org
redzone[.]apl-org[.]online
aljazeerak[.]online
navybd-gov[.]info
crec-bd[.]site
itsupport-gov[.]com
06f82a8d80ec911498e3493ebefa8ad45e102dd887ce2edc11f8f51bafab2e80
ac3dff91982709f575cfbc6954b61130b4eeab5d3759772db220f1b76836be4d
82e99ceea9e6d31555b0f2bf637318fd97e5609e3d4d1341aec39db2e26cf211
b6ae5b714f18ca40a111498d0991e1e30cd95317b4904d2ef0d49937f0552000
```

### Transparent Tribe, to 2021 (Talos, selected, historical)
```
clawsindia[.]com
7thcpcupdates[.]info
armypostalservice[.]com
isroddp[.]com
pmayindia[.]com
drivestransfer[.]com
sharingmymedia[.]com
email[.]gov[.]in[.]attachment[.]drive[.]servicesmail[.]site
```

## Limits
No malware was analysed and no indicator was tested. Country coverage outside India is largely incomplete. See the full report for intelligence gaps and `sources.md` for references.
