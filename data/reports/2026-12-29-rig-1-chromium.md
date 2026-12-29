# Interactive exposure run, chromium — 2026-12-29

Script: `scripts/exposure-run.mjs`. Evaluation build 0.5.0 (production indicator set, adfection-2026 2026.11.02), headless chromium, persistent profile `~/snap/chromium/common/adtripwire-exposure-profile`, 60 s per site, consent accepted where a dialog was recognised, scrolled, one article opened. Capabilities: request_metadata, redirect_chain, response_headers, response_size, frame_ancestry, page_signals.

## Summary

- Sites: 50; loaded 50; consent clicked on 0 (no click means no dialog was recognised, or consent was already stored in this persistent profile); article opened on 38.
- Requests observed by the sensor: 22759. Third-party registrable domains per site, counted by this script from the page's own requests: median 27; 13 loaded site(s) contacted fewer than 10, which suggests few or no ad auctions ran there.
- Detections: 107 (107 suspicious). Contact with documented infrastructure (rules known_infra.*): 0.
- Cumulative in this profile: 3876 detections, 15 known-infrastructure observations, 0 high priority.

## Per site

| # | Site | Loaded | Consent clicked | Article | Requests (sensor) | 3rd-party domains (page) | Detections |
|---:|---|:-:|---|:-:|---:|---:|---|
| 1 | www.vg.no | yes | — | yes | 511 | 31 | — |
| 2 | www.dagbladet.no | yes | — | yes | 405 | 34 | page.hidden_iframe_after_load [suspicious] |
| 3 | www.nettavisen.no | yes | — | yes | 579 | 35 | page.hidden_iframe_after_load [suspicious] |
| 4 | www.tv2.no | yes | — | yes | 461 | 27 | — |
| 5 | www.finn.no | yes | — | yes | 488 | 32 | page.hidden_iframe_after_load [suspicious] |
| 6 | www.seher.no | yes | — | yes | 500 | 38 | page.hidden_iframe_after_load [suspicious] |
| 7 | www.kk.no | yes | — | yes | 474 | 34 | page.hidden_iframe_after_load [suspicious] |
| 8 | www.dinside.no | yes | — | no | 264 | 25 | page.hidden_iframe_after_load [suspicious] |
| 9 | www.klikk.no | yes | — | yes | 291 | 39 | page.hidden_iframe_after_load [suspicious] |
| 10 | www.dailymail.co.uk | yes | — | no | 2 | 0 | — |
| 11 | www.thesun.co.uk | yes | — | no | 25 | 3 | — |
| 12 | www.mirror.co.uk | yes | — | yes | 2461 | 204 | page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious] |
| 13 | nypost.com | yes | — | yes | 844 | 85 | page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious] |
| 14 | www.foxnews.com | yes | — | yes | 470 | 36 | — |
| 15 | www.independent.co.uk | yes | — | yes | 573 | 70 | page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious] |
| 16 | www.express.co.uk | yes | — | yes | 1476 | 110 | — |
| 17 | www.flashscore.com | yes | — | yes | 1029 | 37 | — |
| 18 | www.sofascore.com | yes | — | yes | 510 | 12 | — |
| 19 | www.livescore.com | yes | — | yes | 367 | 11 | — |
| 20 | www.goal.com | yes | — | yes | 587 | 27 | page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious] |
| 21 | www.espn.com | yes | — | yes | 505 | 21 | — |
| 22 | www.azlyrics.com | yes | — | no | 21 | 4 | — |
| 23 | genius.com | yes | — | no | 14 | 3 | — |
| 24 | www.speedtest.net | yes | — | yes | 459 | 81 | page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious] |
| 25 | www.ilovepdf.com | yes | — | yes | 62 | 6 | — |
| 26 | convertio.co | yes | — | no | 27 | 5 | — |
| 27 | www.online-convert.com | yes | — | yes | 147 | 5 | — |
| 28 | www.timeanddate.com | yes | — | yes | 119 | 2 | — |
| 29 | poki.com | yes | — | yes | 542 | 13 | — |
| 30 | www.crazygames.com | yes | — | no | 247 | 6 | — |
| 31 | www.boredpanda.com | yes | — | yes | 352 | 24 | — |
| 32 | 9gag.com | yes | — | no | 100 | 24 | — |
| 33 | lenta.ru | yes | — | yes | 1151 | 41 | page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious]<br>page.hidden_iframe_after_load [suspicious] |
| 34 | ria.ru | yes | — | yes | 457 | 16 | — |
| 35 | www.gazeta.ru | yes | — | yes | 801 | 31 | — |
| 36 | www.kp.ru | yes | — | yes | 262 | 31 | — |
| 37 | www.sports.ru | yes | — | yes | 614 | 10 | — |
| 38 | www.blic.rs | yes | — | yes | 394 | 38 | — |
| 39 | www.kurir.rs | yes | — | yes | 808 | 94 | — |
| 40 | www.b92.net | yes | — | yes | 390 | 19 | page.hidden_iframe_after_load [suspicious] |
| 41 | www.youm7.com | yes | — | yes | 884 | 56 | — |
| 42 | www.masrawy.com | yes | — | no | 8 | 1 | — |
| 43 | www.aljazeera.net | yes | — | yes | 342 | 20 | — |
| 44 | www.alarabiya.net | yes | — | no | 7 | 1 | — |
| 45 | www.hurriyet.com.tr | yes | — | yes | 403 | 34 | — |
| 46 | www.sozcu.com.tr | yes | — | yes | 425 | 32 | page.hidden_iframe_after_load [suspicious] |
| 47 | punchng.com | yes | — | yes | 403 | 30 | — |
| 48 | www.vanguardngr.com | yes | — | no | 12 | 1 | — |
| 49 | www.ndtv.com | yes | — | no | 2 | 0 | — |
| 50 | www.indiatimes.com | yes | — | yes | 484 | 44 | — |

## Detections

| Rule | Severity | Site | Subject hostnames |
|---|---|---|---|
| `page.hidden_iframe_after_load` | suspicious | www.dagbladet.no | js-sec.indexww.com, ssum-sec.casalemedia.com |
| `page.hidden_iframe_after_load` | suspicious | www.nettavisen.no | js-sec.indexww.com, ssum-sec.casalemedia.com |
| `page.hidden_iframe_after_load` | suspicious | www.finn.no | js-sec.indexww.com, ssum-sec.casalemedia.com |
| `page.hidden_iframe_after_load` | suspicious | www.seher.no | js-sec.indexww.com, ssum-sec.casalemedia.com |
| `page.hidden_iframe_after_load` | suspicious | www.kk.no | js-sec.indexww.com, ssum-sec.casalemedia.com |
| `page.hidden_iframe_after_load` | suspicious | www.dinside.no | js-sec.indexww.com, ssum-sec.casalemedia.com |
| `page.hidden_iframe_after_load` | suspicious | www.klikk.no | js-sec.indexww.com, ssum-sec.casalemedia.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | rtb.gumgum.com, sync.pmbmonetize.live |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | rtb.gumgum.com, onetag-sys.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | rtb.gumgum.com, csync.loopme.me |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | rtb.gumgum.com, match.adsrvr.org |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | rtb.gumgum.com, dsp.360yield.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | rtb.gumgum.com, c1.adform.net |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | rtb.gumgum.com, t.adx.opera.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | rtb.gumgum.com, ads.pubmatic.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | onetag-sys.com, eus.rubiconproject.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | adapter.bidmatic.io, ap.lijit.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | adapter.bidmatic.io, public.servenobid.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | adapter.bidmatic.io, syncingbridge.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | adapter.bidmatic.io, onetag-sys.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | adapter.bidmatic.io, cs-rtb.minutemedia-prebid.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | adapter.bidmatic.io, hb.trustedstack.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | adapter.bidmatic.io, u-ams.4dex.io |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | adapter.bidmatic.io, fast.nexx360.io |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | dsp-service.admatic.com.tr, prebid.a-mo.net |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | dsp-service.admatic.com.tr, cm.adform.net |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | dsp-service.admatic.com.tr, x.bidswitch.net |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | dsp-service.admatic.com.tr, pixel.rubiconproject.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | dsp-service.admatic.com.tr, creativecdn.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | dsp-service.admatic.com.tr, ssp-sync.criteo.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | dsp-service.admatic.com.tr, b1sync.outbrain.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | dsp-service.admatic.com.tr, sync.sparteo.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | dsp-service.admatic.com.tr, ittpx.eskimi.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | dsp-service.admatic.com.tr, ad.360yield.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | dsp-service.admatic.com.tr, onetag-sys.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | dsp-service.admatic.com.tr, ms-cookie-sync.presage.io |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | dsp-service.admatic.com.tr, image8.pubmatic.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | sync.connectad.io, cm.adform.net |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | sync.connectad.io, eus.rubiconproject.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | sync.connectad.io, ib.adnxs.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | pbs-cs.yellowblue.io, onetag-sys.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | pbs-cs.yellowblue.io, secure-assets.rubiconproject.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | ortb.feedad.com, fast.nexx360.io |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | ortb.feedad.com, ib.adnxs.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | ortb.feedad.com, u.openx.net |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | ortb.feedad.com, ih.adscale.de |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | ortb.feedad.com, cpm.voisetech.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | ortb.feedad.com, sync.inmobi.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | ortb.feedad.com, rtb2-eu.dsp.feedad.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | fast.nexx360.io, ssp.api.tappx.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | fast.nexx360.io, bids.ws |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | fast.nexx360.io, ortb.vdo.ai |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | fast.nexx360.io, sync.receptivity.io |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | fast.nexx360.io, prebid.cwi.re |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | fast.nexx360.io, ads.us.e-planning.net |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | fast.nexx360.io, ortb.feedad.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | fast.nexx360.io, rtb.gumgum.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | fast.nexx360.io, sync.inmobi.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | fast.nexx360.io, sync.kueezrtb.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | fast.nexx360.io, cookies.nextmillmedia.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | fast.nexx360.io, ms-cookie-sync.presage.io |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | fast.nexx360.io, sync.omni-dex.io |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | fast.nexx360.io, onetag-sys.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | fast.nexx360.io, pbs-cs.openwebmp.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | fast.nexx360.io, exchange.pixfuture.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | fast.nexx360.io, sync.programmaticx.ai |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | fast.nexx360.io, static.qntv.io |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | fast.nexx360.io, pbs-cs.yellowblue.io |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | fast.nexx360.io, s.seedtag.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | fast.nexx360.io, sync.sparteo.com |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | fast.nexx360.io, u-ams.4dex.io |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | fast.nexx360.io, dsp-service.admatic.com.tr |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | fast.nexx360.io, adapter.bidmatic.io |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | fast.nexx360.io, sync.connectad.io |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | elb.the-ozone-project.com, pbs-cs.yellowblue.io |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | cds.connatix.com, pbs-eu-central.ay.delivery |
| `page.hidden_iframe_after_load` | suspicious | www.mirror.co.uk | ortb.feedad.com, pbs-eu-central.ay.delivery |
| `page.hidden_iframe_after_load` | suspicious | nypost.com | elb.the-ozone-project.com, ads.pubmatic.com |
| `page.hidden_iframe_after_load` | suspicious | nypost.com | js-sec.indexww.com, ssum-sec.casalemedia.com |
| `page.hidden_iframe_after_load` | suspicious | www.independent.co.uk | elb.the-ozone-project.com, ads.pubmatic.com |
| `page.hidden_iframe_after_load` | suspicious | www.independent.co.uk | js-sec.indexww.com, ssum-sec.casalemedia.com |
| `page.hidden_iframe_after_load` | suspicious | www.independent.co.uk | elb.the-ozone-project.com, ads.pubmatic.com |
| `page.hidden_iframe_after_load` | suspicious | www.independent.co.uk | js-sec.indexww.com, ssum-sec.casalemedia.com |
| `page.hidden_iframe_after_load` | suspicious | www.goal.com | am-match.taboola.com, ssum.casalemedia.com |
| `page.hidden_iframe_after_load` | suspicious | www.goal.com | am-match.taboola.com, ssbsync.smartadserver.com |
| `page.hidden_iframe_after_load` | suspicious | www.speedtest.net | ssp.api.tappx.com, ittpx.eskimi.com |
| `page.hidden_iframe_after_load` | suspicious | www.speedtest.net | ssp.api.tappx.com, cs-rtb.minutemedia-prebid.com |
| `page.hidden_iframe_after_load` | suspicious | www.speedtest.net | ssp.api.tappx.com, measureadv.com |
| `page.hidden_iframe_after_load` | suspicious | www.speedtest.net | ssp.api.tappx.com, onetag-sys.com |
| `page.hidden_iframe_after_load` | suspicious | www.speedtest.net | ssp.api.tappx.com, user-sync.fwmrm.net |
| `page.hidden_iframe_after_load` | suspicious | www.speedtest.net | ssp.api.tappx.com, sync.sparteo.com |
| `page.hidden_iframe_after_load` | suspicious | www.speedtest.net | ssp.api.tappx.com, syncingbridge.com |
| `page.hidden_iframe_after_load` | suspicious | www.speedtest.net | ssp.api.tappx.com, prebid-match.dotomi.com |
| `page.hidden_iframe_after_load` | suspicious | www.speedtest.net | ssp.api.tappx.com, sync.lunamedia.live |
| `page.hidden_iframe_after_load` | suspicious | www.speedtest.net | ssp.api.tappx.com, sync-us-east.escalax.io |
| `page.hidden_iframe_after_load` | suspicious | www.speedtest.net | ssp.api.tappx.com, secure-assets.rubiconproject.com |
| `page.hidden_iframe_after_load` | suspicious | www.speedtest.net | ssp.api.tappx.com, ap.lijit.com |
| `page.hidden_iframe_after_load` | suspicious | www.speedtest.net | ssp.api.tappx.com, ad.360yield.com |
| `page.hidden_iframe_after_load` | suspicious | www.speedtest.net | ssp.api.tappx.com, ssp-sync.criteo.com |
| `page.hidden_iframe_after_load` | suspicious | www.speedtest.net | ssp.api.tappx.com, cm.adform.net |
| `page.hidden_iframe_after_load` | suspicious | www.speedtest.net | ssp.api.tappx.com, ads.pubmatic.com |
| `page.hidden_iframe_after_load` | suspicious | www.speedtest.net | ssp.api.tappx.com, ssbsync.smartadserver.com |
| `page.hidden_iframe_after_load` | suspicious | lenta.ru | vp.rambler.ru, ep2.adtrafficquality.google |
| `page.hidden_iframe_after_load` | suspicious | lenta.ru | vp.rambler.ru, mc.yandex.com |
| `page.hidden_iframe_after_load` | suspicious | lenta.ru | quiz.rambler.ru, mc.yandex.com |
| `page.hidden_iframe_after_load` | suspicious | www.b92.net | b92adrs.hit.gemius.pl, ls.hit.gemius.pl |
| `page.hidden_iframe_after_load` | suspicious | www.sozcu.com.tr | www.youtube.com, tpc.googlesyndication.com |

## Reading this

- Results come from the extension's own UI protocol (status and detection list), not from parsed console output, so a page cannot forge them.
- No detection of a documented host means that host did not appear in the ad auctions this profile took part in during this run; it says nothing about other profiles, networks, devices or days. The repeated-exposure rule needs three distinct days in the same profile.
- Consent recognition is heuristic; sites where consent was not clicked ran fewer or no auctions.
