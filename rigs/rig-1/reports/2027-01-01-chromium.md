# Interactive exposure run, chromium — 2027-01-01

Script: `scripts/exposure-run.mjs`. Evaluation build 0.5.0 (production indicator set, adfection-2026 2026.11.02), headless chromium, persistent profile `~/snap/chromium/common/adtripwire-exposure-profile`, 60 s per site, consent accepted where a dialog was recognised, scrolled, one article opened. Capabilities: request_metadata, redirect_chain, response_headers, response_size, frame_ancestry, page_signals.

## Summary

- Sites: 50; loaded 50; consent clicked on 1 (no click means no dialog was recognised, or consent was already stored in this persistent profile); article opened on 37.
- Requests observed by the sensor: 20391. Third-party registrable domains per site, counted by this script from the page's own requests: median 27; 13 loaded site(s) contacted fewer than 10, which suggests few or no ad auctions ran there.
- Detections: 78 (78 suspicious). Contact with documented infrastructure (rules known_infra.*): 0.
- Cumulative in this profile: 4155 detections, 15 known-infrastructure observations, 0 high priority.

## Per site

| # | Site | Loaded | Consent clicked | Article | Requests (sensor) | 3rd-party domains (page) | Detections |
|---:|---|:-:|---|:-:|---:|---:|---|
| 1 | www.vg.no | yes | — | yes | 471 | 30 | — |
| 2 | www.dagbladet.no | yes | — | yes | 342 | 24 | page.hidden_iframe_after_load [suspicious] |
| 3 | www.nettavisen.no | yes | — | yes | 523 | 33 | page.hidden_iframe_after_load [suspicious] |
| 4 | www.tv2.no | yes | — | yes | 401 | 29 | page.hidden_iframe_after_load [suspicious] |
| 5 | www.finn.no | yes | — | yes | 435 | 28 | — |
| 6 | www.seher.no | yes | — | yes | 480 | 38 | page.hidden_iframe_after_load [suspicious] |
| 7 | www.kk.no | yes | — | yes | 462 | 28 | page.hidden_iframe_after_load [suspicious] |
| 8 | www.dinside.no | yes | — | no | 249 | 25 | page.hidden_iframe_after_load [suspicious] |
| 9 | www.klikk.no | yes | — | yes | 234 | 36 | page.hidden_iframe_after_load [suspicious] |
| 10 | www.dailymail.co.uk | yes | — | no | 2 | 0 | — |
| 11 | www.thesun.co.uk | yes | — | no | 25 | 3 | — |
| 12 | www.mirror.co.uk | yes | — | no | 979 | 131 | page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious] |
| 13 | nypost.com | yes | — | yes | 810 | 78 | page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious] |
| 14 | www.foxnews.com | yes | — | yes | 460 | 38 | — |
| 15 | www.independent.co.uk | yes | — | yes | 737 | 103 | page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious] |
| 16 | www.express.co.uk | yes | — | yes | 891 | 91 | — |
| 17 | www.flashscore.com | yes | — | yes | 1038 | 38 | — |
| 18 | www.sofascore.com | yes | — | yes | 505 | 14 | — |
| 19 | www.livescore.com | yes | — | yes | 365 | 12 | — |
| 20 | www.goal.com | yes | — | yes | 578 | 27 | page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious] |
| 21 | www.espn.com | yes | — | yes | 500 | 21 | — |
| 22 | www.azlyrics.com | yes | — | no | 21 | 4 | — |
| 23 | genius.com | yes | — | no | 14 | 3 | — |
| 24 | www.speedtest.net | yes | — | yes | 433 | 70 | page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious] |
| 25 | www.ilovepdf.com | yes | — | yes | 59 | 5 | — |
| 26 | convertio.co | yes | — | no | 16 | 5 | — |
| 27 | www.online-convert.com | yes | — | yes | 147 | 6 | — |
| 28 | www.timeanddate.com | yes | — | yes | 119 | 2 | — |
| 29 | poki.com | yes | selector .qc-cmp2-summary-buttons button[mode=primary] | yes | 555 | 13 | — |
| 30 | www.crazygames.com | yes | — | no | 273 | 7 | — |
| 31 | www.boredpanda.com | yes | — | yes | 313 | 22 | — |
| 32 | 9gag.com | yes | — | no | 93 | 21 | — |
| 33 | lenta.ru | yes | — | yes | 1015 | 41 | page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious] |
| 34 | ria.ru | yes | — | yes | 477 | 17 | — |
| 35 | www.gazeta.ru | yes | — | yes | 1017 | 34 | page.hidden_iframe_after_load [suspicious] |
| 36 | www.kp.ru | yes | — | yes | 291 | 31 | — |
| 37 | www.sports.ru | yes | — | yes | 559 | 10 | — |
| 38 | www.blic.rs | yes | — | yes | 395 | 37 | — |
| 39 | www.kurir.rs | yes | — | yes | 898 | 95 | — |
| 40 | www.b92.net | yes | — | yes | 304 | 19 | page.hidden_iframe_after_load [suspicious] |
| 41 | www.youm7.com | yes | — | yes | 883 | 59 | page.hidden_iframe_after_load [suspicious] |
| 42 | www.masrawy.com | yes | — | no | 8 | 1 | — |
| 43 | www.aljazeera.net | yes | — | yes | 397 | 23 | — |
| 44 | www.alarabiya.net | yes | — | no | 7 | 1 | — |
| 45 | www.hurriyet.com.tr | yes | — | yes | 380 | 31 | — |
| 46 | www.sozcu.com.tr | yes | — | yes | 445 | 33 | page.hidden_iframe_after_load [suspicious] |
| 47 | punchng.com | yes | — | yes | 419 | 32 | — |
| 48 | www.vanguardngr.com | yes | — | no | 11 | 1 | — |
| 49 | www.ndtv.com | yes | — | no | 2 | 0 | — |
| 50 | www.indiatimes.com | yes | — | yes | 353 | 42 | — |

## Detections

| Rule | Severity | Site | Subject hostnames |
|---|---|---|---|
| `page.hidden_iframe_after_load` | suspicious | www.dagbladet.no | js-sec.indexww.com, ssum-sec.casalemedia.com |
| `page.hidden_iframe_after_load` | suspicious | www.nettavisen.no | js-sec.indexww.com, ssum-sec.casalemedia.com |
| `page.hidden_iframe_after_load` | suspicious | www.tv2.no | cd7ced6bd307c1d047c41b09c99abd87.safeframe.googlesyndication.com, inviso.rampanel.com |
| `page.hidden_iframe_after_load` | suspicious | www.seher.no | js-sec.indexww.com, ssum-sec.casalemedia.com |
| `page.hidden_iframe_after_load` | suspicious | www.kk.no | js-sec.indexww.com, ssum-sec.casalemedia.com |
| `page.hidden_iframe_after_load` | suspicious | www.dinside.no | js-sec.indexww.com, ssum-sec.casalemedia.com |
| `page.hidden_iframe_after_load` | suspicious | www.klikk.no | js-sec.indexww.com, ssum-sec.casalemedia.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | sync.kueezrtb.com, secure-assets.rubiconproject.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | sync.kueezrtb.com, ssbsync.smartadserver.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | sync.kueezrtb.com, onetag-sys.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | sync.kueezrtb.com, sync.rbstsystems.live |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | ms-cookie-sync.presage.io, ssbsync.smartadserver.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | ms-cookie-sync.presage.io, secure-assets.rubiconproject.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | ms-cookie-sync.presage.io, prebid.admatic.de |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | pbs-cs.yellowblue.io, onetag-sys.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | pbs-cs.yellowblue.io, secure-assets.rubiconproject.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | usync.ingage.tech, cm.adform.net |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | usync.ingage.tech, ib.adnxs.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | usync.ingage.tech, sync.1rx.io |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | sync-eu.connectad.io, ap.lijit.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | dsp-service.admatic.de, onetag-sys.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | dsp-service.admatic.de, ms-cookie-sync.presage.io |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | dsp-service.admatic.de, ad.360yield.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | dsp-service.admatic.de, u-ams.4dex.io |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | dsp-service.admatic.de, pbs-cs.yellowblue.io |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | dsp-service.admatic.de, sync.sparteo.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | dsp-service.admatic.de, ittpx.eskimi.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | dsp-service.admatic.de, sync.kueezrtb.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | dsp-service.admatic.de, prebid.a-mo.net |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | dsp-service.admatic.de, creativecdn.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | dsp-service.admatic.de, c1.adform.net |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | dsp-service.admatic.de, x.bidswitch.net |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | dsp-service.admatic.de, b1sync.outbrain.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | dsp-service.admatic.de, ap.lijit.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | dsp-service.admatic.de, ssp-sync.criteo.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | dsp-service.admatic.de, image8.pubmatic.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | js-sec.indexww.com, ssum-sec.casalemedia.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | sync-eu.connectad.io, x.bidswitch.net |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | sync-eu.connectad.io, cm.adform.net |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | elb.the-ozone-project.com, ads.pubmatic.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | sync-eu.connectad.io, u.openx.net |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | onetag-sys.com, eus.rubiconproject.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | cs-server-s2s.yellowblue.io, onetag-sys.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | cs-server-s2s.yellowblue.io, secure-assets.rubiconproject.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | sync-eu.connectad.io, ssp.wp.pl |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | user-sync.fwmrm.net, pbs-eu-central.ay.delivery |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | usync.ingage.tech, id5-sync.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | usync.ingage.tech, eb2.3lift.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | usync.ingage.tech, ssbsync-global.smartadserver.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | usync.ingage.tech, cs-server-s2s.yellowblue.io |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | usync.ingage.tech, cs-rtb.minutemedia-prebid.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | usync.ingage.tech, ads.pubmatic.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | usync.ingage.tech, secure-assets.rubiconproject.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | usync.ingage.tech, u.openx.net |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | usync.ingage.tech, ap.lijit.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | usync.ingage.tech, pbs-eu-central.ay.delivery |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | sync-eu.connectad.io, pixel.rubiconproject.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | sync-eu.connectad.io, creativecdn.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | sync-eu.connectad.io, ib.adnxs.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | sync-eu.connectad.io, eus.rubiconproject.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | cdn.connectad.io, sync-eu.connectad.io |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | ssp.wp.pl, cdn.connectad.io |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | ssp.wp.pl, js.adscale.de |
| `page.hidden_iframe_after_load` | suspicious | nypost.com | elb.the-ozone-project.com, ads.pubmatic.com |
| `page.hidden_iframe_after_load` | suspicious | nypost.com | js-sec.indexww.com, ssum-sec.casalemedia.com |
| `page.hidden_iframe_after_load` | suspicious | www.independent.co.uk | elb.the-ozone-project.com, ads.pubmatic.com |
| `page.hidden_iframe_after_load` | suspicious | www.independent.co.uk | js-sec.indexww.com, ssum-sec.casalemedia.com |
| `page.hidden_iframe_after_load` | suspicious | www.goal.com | am-match.taboola.com, ssbsync.smartadserver.com |
| `page.hidden_iframe_after_load` | suspicious | www.goal.com | am-match.taboola.com, ssum.casalemedia.com |
| `page.hidden_iframe_after_load` | suspicious | www.speedtest.net | pbs-cs.yellowblue.io, secure-assets.rubiconproject.com |
| `page.hidden_iframe_after_load` | suspicious | www.speedtest.net | pbs-cs.yellowblue.io, onetag-sys.com |
| `page.hidden_iframe_after_load` | suspicious | www.speedtest.net | onetag-sys.com, eus.rubiconproject.com |
| `page.hidden_iframe_after_load` | suspicious | lenta.ru | vp.rambler.ru, mc.yandex.com |
| `page.hidden_iframe_after_load` | suspicious | lenta.ru | vp.rambler.ru, ep2.adtrafficquality.google |
| `page.hidden_iframe_after_load` | suspicious | www.gazeta.ru | vp.rambler.ru, mc.yandex.com |
| `page.hidden_iframe_after_load` | suspicious | www.b92.net | b92adrs.hit.gemius.pl, ls.hit.gemius.pl |
| `page.hidden_iframe_after_load` | suspicious | www.youm7.com | imasdk.googleapis.com, tpc.googlesyndication.com |
| `page.hidden_iframe_after_load` | suspicious | www.sozcu.com.tr | www.youtube.com, tpc.googlesyndication.com |

## Reading this

- Results come from the extension's own UI protocol (status and detection list), not from parsed console output, so a page cannot forge them.
- No detection of a documented host means that host did not appear in the ad auctions this profile took part in during this run; it says nothing about other profiles, networks, devices or days. The repeated-exposure rule needs three distinct days in the same profile.
- Consent recognition is heuristic; sites where consent was not clicked ran fewer or no auctions.
