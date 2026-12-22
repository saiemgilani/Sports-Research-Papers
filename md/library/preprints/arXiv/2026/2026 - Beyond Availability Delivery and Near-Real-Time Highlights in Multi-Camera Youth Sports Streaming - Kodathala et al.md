<!-- source: library/preprints/arXiv/2026/2026 - Beyond Availability Delivery and Near-Real-Time Highlights in Multi-Camera Youth Sports Streaming - Kodathala et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.34003 -->
<!-- authors: Sai Varun Kodathala, Prashanth Pollishetty, Jaylen Cargill, Derek Burgess -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-22; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Beyond Availability: Delivery and Near-Real-Time Highlights in Multi-Camera Youth Sports Streaming

                                                         Beyond Availability: Delivery and Near-Real-Time
                                                        Highlights in Multi-Camera Youth Sports Streaming
                                                    Sai Varun Kodathala              Prashanth Pollishetty               Jaylen Cargill           Derek Burgess
                                                                             Research and Development, Sports Vision, Inc., Excelsior, MN
                                                                                      Contact: support@sportsvision.ai



                                         Abstract                                                               not say how much media time the flow carries, and media time
                                         Live-stream availability, media-time advancement and high-             delivered still says nothing about what reaches an audience as
                                         light publication are distinct operational outcomes. We mea-           a product.
arXiv:2612.34003v1 [cs.CV] 21 Dec 2026




                                         sured all three over one weekend session of a youth basketball            Youth and amateur sport is a setting where both differences
                                         league, 28 scheduled games on three courts, filmed by unat-            matter. Games are filmed by phones, several courts run at once
                                         tended phones and streamed through a commercial live-video             in one building, the uplink is whatever the venue provides, and
                                         platform, from deployment records and published artifacts,             no engineer is on site. Participation is large: more than eight
                                         with film timing from approximate author records. On day 1,            million participants in United States school sport in 2024–25,
                                         across 528 observed stream-minutes in a 69-minute period,              as reported in [5]. The streams feed viewers, recordings and
                                         playlists listed new video in 99.3% of conditional ten-second          automated production.
                                         windows while pooled advancement was 0.49 seconds of me-                  This paper reports a field study of one such deployment
                                         dia per wall-clock second (Delivered Media Ratio, DMR);                across both layers: one weekend session of a youth basketball
                                         the six identifiers present throughout accumulated media-time          league, 28 scheduled games on three adjacent courts, filmed
                                         deficits of 20–41 minutes by its end, unrecovered within the           by unattended phones and streamed through a commercial
                                         trace; three continuing identifiers rose from a pooled DMR of          live-video platform. On day 1 we observed the delivery layer:
                                         0.61 to 1.05 during the shutdown wind-down; and court-level            the live playlists that a viewer’s player reads. The central con-
                                         arrival unions spent 1.3–2.1% of interarrival time in long gaps,       dition is stated up front: across 528 observed stream-minutes
                                         below every individual stream’s occupancy but above the mean           in a 69-minute period, pooled playlist advancement was 0.49
                                         of a block-rotation reference. On day 2, under a revised rig,          seconds of media per wall-clock second, about 29 seconds
                                         camera streams advanced at a pooled logger-reported DMR of             of newly listed media time per wall-clock minute, while the
                                         0.99 over 29.7 arrival-span hours. Above that delivery layer, a        playlists kept listing new media. Degradation appeared as per-
                                         proprietary production system, treated throughout as a black           sistent partial playlist advancement: inside their listing spans,
                                         box, published branded near-real-time highlights: 11 of 13             streams listed new video in 99.3% of ten-second windows, a
                                         scheduled games had a highlight set with system-recorded               level at which binary liveness alone conceals the magnitude
                                         public availability before the scheduled 15:00 session cutoff,         of under-advancement, while the accumulated media-time
                                         meeting the session-level near-real-time criterion this paper          deficits remained outstanding at the end of the observed trace.
                                         defines, and first recorded sets were within 60, 90 and 120               On day 2, run with a revised rig whose camera streams
                                         minutes of scheduled start for 2, 7 and 9 of the 13 games.             advanced at a median ratio of 1.00 within observed spans,
                                         All 12 nonempty page sets preceded the cutoff at a median              we measured the layer above: what got published during the
                                         scheduled-start lag of 77 minutes; their records contain 293           deployment, and how quickly. An automated production sys-
                                         clip instances, each in landscape and portrait. The public             tem ran during the live session, and branded highlight sets’
                                         record extended further: a board carried 16 weekend finals             public availability on per-game pages was system-recorded
                                         from courtside scoresheets, and a recap film closed on all 16.         within the scheduled session; finals from the league’s court-
                                         We propose reporting playlist advancement and gap continuity           side scorekeeper sheets went onto a public board; and recap
                                         alongside availability, and evaluating near-real-time highlights       films followed. The production method, from clip selection
                                         through explicit output records, named denominators and pub-           to the establishing of finals from sheets, is proprietary and
                                         lic schedule anchors, which lets a closed production system            treated as a black box. What we measure is the output: counts,
                                         demonstrate the capability without disclosing how it works.            games, times, forms and the published record’s coverage, each
                                                                                                                number tracing to a recorded log or a published page. We call
                                         1   Introduction                                                       a highlight set session-level near-real-time (NRT), a conven-
                                         A live stream is usually judged first by whether it is up. Dash-       tion of this paper, when its recorded public-availability time
                                         boards report connected inputs and uptime, and a liveness              precedes the session cutoff, the scheduled end of the day’s
                                         probe asks whether the playlist is still advancing. Player-side        final game slot (Section 4).
                                         studies go further and measure join time, buffering and live              The paper evaluates two implications that operational dash-
                                         latency as a viewer experiences them [1–4]. A playlist liveness        boards invite. First, does frequent playlist advancement estab-
                                         indicator says whether new media keeps being listed. It does           lish that media time keeps pace with wall time? Second, does


                                                                                                            1
positive sampled status of a game’s page-associated angles               or platform instrumentation: passive observation of the seg-
guarantee a recorded highlight set on that page? The deploy-             mented playlists [9] of several broadcasters that share one
ment supplies a counterexample to each: day 1’s playlists                venue network during an operating period of a shared-venue
listed almost continuously while advancing at half of real time,         event, which shows how far media time advances and how the
and day 2’s one zero-clip page sat behind page-associated                cameras relate, but not what a player rendered.
angles recorded live at all 46 of its slot’s snapshots. The two             Video analytics under constrained delivery. Analytics
observations come from different days and are reported as                systems treat bandwidth as something to adapt to: AWStream
separate layer measurements: the first is tested quantitatively          [10] and DDS [11] trade stream quality against inference accu-
across thousands of windows, the second through an output                racy, Chameleon [12] tunes analysis configurations over time,
census and one informative missing-output case, so the argu-             Reducto [13] filters frames at the camera, and streaming per-
ment is that different operational questions require separate            ception [14] scores a model against the state of the world when
measurements, not that one layer’s performance determines                its output is ready. There, degradation is a control variable
the other’s.                                                             chosen by the system, and the pipelines’ internals are open
   We make three contributions:                                          to the experimenter. In our deployment degradation was ob-
                                                                         served rather than experimentally imposed, and the production
    • A field characterization of persistent partial playlist            system above the streams is measured from its outputs alone.
      advancement (Sections 5.1–5.3): a playlist-side study                 Sports video, highlights and multi-phone capture.
      of day 1 at DMR 0.49 over 528 stream-minutes, with its             Benchmarks for action spotting and fine-grained recognition
      deficit, gap and continuity structure; a matched-identifier        in sport [15–17] are built from complete broadcast or curated
      comparison across the shutdown wind-down, in which                 recordings. Automated highlight production systems have
      the three streams that kept running rose from 0.58–0.63            been described and evaluated by their builders, including live
      to 1.00–1.09 within minutes as the number of listing               deployments at professional tournaments [18]; there, selection
      identifiers fell; and cross-camera gap complementarity             quality and architecture are reported by authors with full ac-
      read against a rotation null.                                      cess to the system. We measure something different and from
    • An output-side accounting of near-real-time high-                  the opposite side: the publication behavior of a closed produc-
      lights under separately measured delivery (Sec-                    tion system at a live amateur event, from its outputs alone, with
      tions 5.4–5.7): the full per-page ledger of day 2’s 293            the method off limits, which is closer in spirit to a reporting
      published clips (11 of 13 scheduled games with a set be-           standard than to a benchmark. MoVi [19] showed that several
      fore the session cutoff; first sets within 60/90/120 minutes       phones at one social event carry complementary views, and
      for 2/7/9 of 13; all 12 timed sets pre-cutoff at a median of       our earlier study of amateur volleyball [5] evaluated analysis
      77 minutes), the published 16-final board and the films,           on recordings after the event. These studies do not jointly
      and the rate analysis, with day-2 camera streams at a              characterize playlist advancement, cross-camera arrival com-
      median DMR of 1.00 measured alongside.                             plementarity and near-real-time highlights at a shared-venue
    • Metrics and reporting conventions for both layers                  amateur sports event, which is what this paper adds.
      (Sections 4 and 6): Delivered Media Ratio, gap oc-
      cupancy and windowed continuity, computable from                   3   Deployment and Study Design
      playlist logs alone, and a method-blind output-side re-            Event. One weekend session of a youth basketball league
      porting set (the ledger, rates with named denominators,            in a three-court community gym in the United States: 28
      latency against a public anchor, a named session cutoff)           scheduled games in hourly slots from 10 AM, 15 on day 1
      under which a closed production system can be held to              and 13 on day 2, three courts in parallel until each day’s final
      near-real-time highlight claims.                                   slot, courts separated by divider curtains. Games started and
                                                                         ended on the officials’ schedule, not on the clock. Day 1
2    Related Work                                                        is the day whose delivery layer we trace in depth; day 2 is
Measuring live video delivery. Measurement studies of user-              the day whose publication output we account for in full; the
generated live streaming describe the delivery chain and its             published league record and the films are reported for the
delays [1], the quality of experience of mobile live broad-              whole weekend. The per-game highlight product ran for the
casts [2] and the workload of crowdsourced live platforms                first time on day 2, day 1’s published outputs being its finals
[6]. Player-side studies show that buffering is the strongest            and an evening film, which fixes the asymmetric design: there
factor in engagement, most of all for live content [3], and              is no day-1 publication ledger to match.
that stream quality causally affects viewer behavior [4]; buffer            Capture. On day 1, eight phones were deployed for court-
occupancy is the signal on which rate adaptation acts [7]. Live-         long streaming, two on Court 1 and three each on Courts 2
lyzer [8] isolates the first-mile ingest leg and measures how            and 3 (Figure 1), all on the venue’s wireless network. On day 2,
broadcaster applications react to emulated uplink conditions,            phones covered each court from three positions on court-long
one broadcaster at a time. Those studies instrument clients,             streams, each court’s per-game streams were republished by a
broadcasters or platform infrastructure directly; we instrument          relay node at the court, and the phones’ court-long streams ran
none of these, and rendered playback in particular is not mea-           in parallel, so the rig differed between the days. No operator
sured here. Our vantage point requires no client, broadcaster            attended the cameras during play; on day 2 a coordinator


                                                                     2
                                                   C1-a
                              Court 1
                                                                               (99th percentile 0.59 s, maximum 1.6 s). These figures give
                                                                               the typical arrival-time resolution, approximately one second,
                                                                               and we report gaps in whole seconds. The trace holds 11,307
            C1-b
                                                                               segments (median duration 1.03 s) with no discontinuity tag,
                                                   C2-a
                              Court 2                                          and no missing media sequence numbers were observed within
                                                   C2-b                        the observed sequence ranges.
                                                                                  What the day-1 trace establishes. The trace records me-
            C2-c
                                                   C3-a
                                                                               dia time listed at the observed playlist endpoint. Two side
                              Court 3                                          checks tie listing to retrievable video: the recorder sent a
            C3-b                                                               one-byte range request for every newly listed segment and all
                                                                               were answered with a size, and about every two minutes it
            C3-c
                   phone camera, day-1 positions shown
                                                                               demultiplexed a twelve-second sample of each stream (264
                   day-2 relay node, one per court (placement schematic)       samples), all of which returned frames, at a median of 28.7
                    divider curtain
                                                                               frames per second and with 6.0% of sampled media time in
Figure 1: Venue and day-1 camera positions (schematic, not to scale):          frame-timestamp holes longer than 80 ms. Segments were
eight phone cameras cover three adjacent courts. Day 2 filmed each             not downloaded in full and no player was run, so the trace
court from three positions and added a relay node per court; the relay         does not establish what a viewer saw, when a player would
marker’s placement is schematic, and day-2 camera positions are not            have stalled, or which seconds of play the listed media shows;
drawn.                                                                         playlists carry no capture timestamps. For the delivery layer,
                                                                               delivered always means listed in the live playlist.
                                                                                  Day-1 populations. Nine stream identifiers appeared for
                                                                               the eight cameras. Six listed throughout P . On Court 3 one
                                                                               identifier stopped at 14:22, a second stopped at 14:37 and a
                                                                               new one began at 14:38; the logs do not show which phone
                                                                               restarted, so identifiers are not merged and individual phones
                                                                               on Court 3 are not identified. The span of an identifier is
Figure 2: Frames from the stored streams of two camera positions               the run of whole minute bins from its first to its last arrival
on Court 2 during one day-1 game (left: C2-b, right: C2-c; different
                                                                               in P . The conditional population is the 528 stream-minutes
moments). The band containing players, officials and spectators is
                                                                               inside spans; the scheduled population is eight cameras for 69
blurred for publication.
                                                                               minutes, 552 camera-minutes, in which the 24 minutes outside
monitored capture health remotely.                                             every span count as empty (Table 2). Ten-second windows are
    Delivery path. Each phone pushed video to a commercial                     the six clock-aligned windows of each minute bin.
live-video platform, which transcoded it and served it on a pub-                  Ramp-down. From 14:47 on day 1 the phones were
lic watch page as HTTP Live Streaming [9] (Figure 2). Each                     switched off by hand in groups while the recorder ran; the
game was also published as its own set of streams derived from                 order was not planned and the instants were not timed. The
the camera streams: on day 1, 35 per-game streams across                       number of streams in a minute is the number of identifiers
the 15 games, derived by the platform and stored; on day 2,                    with at least one arrival in it.
per-game streams republished through the court relay nodes                        Stored streams. For each of day 1’s 35 per-game streams
(35 relay streams) plus 7 published directly from phones.                      over the whole day we take the platform’s start and end times
    Day-1 playlist trace. From 13:38 to 14:55 local time a                     and the duration of video stored, and define the archive ratio
recorder in a cloud region polled the top-rendition media                      as stored duration over the time between start and end. It is a
playlist of every live camera stream, one independent loop                     different observable from DMR and is reported separately.
per stream; the poll counts and timing statistics of this para-                   Network tests. On day 1 between 14:02 and 14:28, inside
graph cover the camera streams, and the per-game streams                       P , a browser test was run six times on phones at the court
enter only the stored-stream comparison of Section 5.1. A                      doors on the venue network. It measured latency before an
poll started 1.0 s after the previous one started, or when the                 upload and then a sustained upload of 20–30 s, counting the
previous one and its segment checks had finished, whichever                    seconds in which no bytes went through. These tests are
was later. An arrival is a poll that lists at least one segment                context only, and they add load of their own.
not seen before (the first poll of a stream is excluded); it is                   Day-2 playlist trace. A logging service polled the media
timestamped at request start and carries the summed EXTINF                     playlist of every live stream and recorded, per poll, the HTTP
durations of its new segments. The main observation period                     status, latency, and newly listed segments with durations; it
P is the half-open interval [13:38:00, 14:47:00), 69 minutes,                  also probed segment sizes and periodically demultiplexed
which ends where the shutdown-related decline in listing iden-                 short samples (“frame probes”). The day holds 350,493 polls
tifiers began as the phones were switched off by hand. In P the                across the polled endpoints; 1.0% returned a non-200 status
recorder made 31,303 polls, none of which failed. The interval                 and are excluded. 53 stream identifiers show two or more
between polls had a median of 1.0 s, a 99th percentile of 1.5 s                arrivals, and their arrival spans sum to 63.4 span-hours (the
and a maximum of 3.3 s; responses took a median of 0.42 s                      class rows of Table 6 round to 63.3); the poll count exceeds


                                                                           3
what those spans at the roughly two-second cadence would                     Scorekeeper sheets and the board. The league keeps
give because an endpoint is polled for as long as it is registered,       score on paper sheets at each court; the sheets are the official
including while it lists nothing new. Polling cadence is about            record. Over the weekend 25 sheet photographs were captured
two seconds and less uniform than day 1’s dedicated recorder,             courtside; photographs and games need not correspond one
so day-2 gap statistics are subject to polling-resolution and             to one. The public board reports published finals as two team
cadence effects, for which we derive no one-sided bound; all              names and two final scores; the method by which a final
day-2 comparisons use this one instrument and share its ca-               is established from a sheet lies inside the same disclosure
dence and failure handling. Class-level G6 pools the gaps of              boundary as the rest of the production system. The board’s
a class’s streams, weighting each gap by its length. Spans                contents (teams, scores, court, slot) and, for day 2, the recorded
run from first to last arrival, identifier restarts leave the time        publication times of five of its six finals are the observables
between an identifier’s spans outside every span, and one                 this paper uses. We analyze no sheet contents beyond the
scheduled game was not played; whole-span DMRs are the                    published finals.
logger’s reported totals over each identifier’s span, so we refer            Measurement scope. The production system is proprietary
to them as logger-reported whole-span values. Day-2 camera                and treated as a black box; that it ran automated is an author-
spans are conditional on listing, the analogue of day 1’s con-            reported deployment characteristic, not a measured result. For
ditional population. For scale, three camera positions across             the highlights layer the paper measures outputs: counts, timing,
the 13 scheduled hourly game-slots correspond to 39 nominal               coverage, duration, orientation, and the published record, the
camera-position-hours (36 over the 12 represented games),                 view available from the public pages and from the delivery
and the accumulated camera identifier-span duration is 76%                and publication logs.
of that nominal quantity; this is a nominal exposure compar-
ison, not measured schedule coverage, since the records do                4    Metrics
not map span hours onto scheduled exposure, and it is not                 Let stream s have arrivals at times tsj carrying dsj seconds
strictly analogous to day 1’s scheduled DMR of 0.46 (Table 2),            ∑︁ media. For a half-open wall-clock window w, Ms (w) =
                                                                          of
whose exposure mapping is exact. At the roughly two-second                   j: tsj ∈w dsj is the media time first listed in w; an arrival’s
cadence the 350,493 polls correspond to about 195 endpoint-               media is assigned whole to the window of its poll.
hours of polling against the 63.4 arrival-span hours, consistent             Delivered Media Ratio.
with polling registered endpoints outside their arrival spans;
neither that allocation nor per-class poll quality is recorded.                              DMRs (w) = Ms (w) / |w|.                    (1)
   Operation log. On day 2 a coordinator process snapshotted                                                        ∑︁             ∑︁
                                                                          Pooled values are ratios of totals,          s Ms (ws )/   s |ws |.
the deployment about once a minute: which streams were live,              DMR = 1 means that listed media time equals elapsed time
each camera’s state, and the public watch link of each game               over the window. It is an accounting ratio and an operational
page. It holds 229 usable snapshots over the 263 minute-bins              statistic: it is not a count of lost frames, it does not locate a
from 10:04 to 14:26 inclusive; rows recording polling errors              cause along the path, and it does not say which seconds of
rather than state, and minutes with no row, account for the re-           the event are absent or whether they exist upstream. We use
mainder, so the log establishes sampled states, not continuous            one-minute bins for time series. On day 2’s instrument, an
availability. The snapshots carry 1,423 camera-state checks               arrival is a 200 poll listing at least one segment whose media
(94.5% “ok”; an average of 6.2 per snapshot, as not every                 sequence number was not seen before on that identifier, so a
snapshot checks every camera) and a median of 16 angles live              segment re-listed later counts once; because that logger also
at once, where an “angle” is any live stream of a court, camera           sees backlog that a stream lists late, a whole-span DMR can
streams and their per-game republications counted together,               exceed 1. On day 2 no camera stream exceeded 1.05, which
so the count exceeds the nine camera positions.                           bounds the net whole-span surplus of any identifier at about
   Publication record. For each day-2 game page, the publica-             5% of its exposure; it does not bound gross backlog within
tion record provides the number, durations and orientations of            spans, where delayed listing and under-delivery can offset,
the published clips and the recorded time of public availability,         and says nothing about exposure outside spans.
to the second, on the deployment’s own clock, the same clock                 Arrival gaps and gap occupancy. A gap gi is the time
the schedule and the operation log use. That timestamp means              between consecutive arrivals of a stream inside the period.
system-recorded public availability: the system’s record of               With one-second polling, gaps cluster at whole seconds, so
when the set was being publicly served, not independently                 thresholds sit half-way between steps: a gap of k s or more is
verified audience availability. The timestamp stamps the set              one with gi ≥ k − 0.5. Gap occupancy
as a whole, one per page: the record attaches the clip counts,                                ∑︂                       /︁ ∑︂
durations and both orientations to that set, does not time in-                         Gk =        gi 1[gi ≥ k − 0.5]         gi         (2)
                                                                                                 i                            i
dividual clips or orientations separately, and does not track
whether a page was later updated, so per-page counts describe             is the share of time spent in such gaps, counting each qualify-
the set as recorded; an external replication would poll the pub-          ing gap whole. The denominator sums the gaps themselves,
lic pages directly (Section 6). Recap film timing comes from              the time from a stream’s first to its last arrival inside the period,
the authors’ approximate records and sits outside the measured            so exposure before the first and after the last arrival is excluded;
claims.                                                                   the span-based shares in the tables read against this interarrival


                                                                      4
exposure. Segmented delivery has gaps by construction, so                 Table 1: Observation units, exposures and anchors of the main
they are read against a reference: the same streams at reduced            quantities.
concurrency. Gk describes playlist advancement; it is not a
measure of viewer stall time.                                             quantity       unit          exposure / anchor   meaning

   Cumulative deficit. Bs (t) = (t−ts,0 )−Ms ([ts,0 , t)), with           day-1 DMR identifier        minute bins in span listed media / wall time
                                                                          day-2 DMR identifier        logger arrival span logger-reported ratio
ts,0 the start of the span. Minutes with DMR > 1 reduce it, so
                                                                          gap occ. Gk gap             first–last arrival  exposure share in gaps
a deficit that keeps growing separates sustained under-delivery           highlight lag page set      sched. slot start   recorded avail. − start
from batching that is made up within the trace.                           NRT coverage sched. game 15:00 cutoff           first set precedes cutoff
   Windowed continuity. For a set Ws of non-overlapping                   clip density  pub. instance repr. game-hour     recorded output density
                                                                          finals cover. pub. matchup sched./repr. games board entry present
windows of length W and a threshold τ ,

       CW,τ (s) = |{w ∈ Ws : Ms (w) ≥ τ }| / |Ws | .           (3)        at 2 PM and slots are one hour. The cutoff is a recorded, repro-
                                                                          ducible boundary taken from the public schedule; the day’s
C10,0+ , the share of ten-second windows with Ms (w) > 0, is              last recorded playlist arrivals occurred shortly after 15:00,
a binary liveness measure; raising τ toward W turns it into a             useful context rather than part of the definition, and the last
delivery measure.                                                         recorded highlight set preceded them. The criterion’s inputs
    Court-level quantities. A court’s arrival process is the              are recorded quantities only; it allows the greatest scheduled-
union of the arrivals of its stream identifiers, which does not de-       start-relative lag for opening-slot games, with slack running
pend on which phone an identifier belongs to; court-level gaps            up to just under 300 minutes for the opening slot and just
and Gk are computed on∑︁     it. For media  volume we report              under 60 for the final one, and the fixed-threshold lag profile
                        1
                                     (︁                     )︁ the        of Table 8 reads alongside it. The day-2 finals, three of which
capped share S = |W|           w min 1, maxs Ms (w)/|w| over
                                                                          were recorded after the cutoff, show that the cutoff separates
the 414 ten-second windows of P , choosing the best identi-
                                                                          publication outcomes in this deployment; for highlight sets,
fier per window, against the same quantity for the best single
                                                                          the session criterion classifies 11 of 13 scheduled games as
identifier. The union measures continuity of playlist arrivals,
                                                                          receiving NRT highlights, and the scheduled-start lag distribu-
the capped share measures listed media volume within aligned
                                                                          tion of Section 5.5 distinguishes their publication times within
windows, and neither establishes common capture-time cov-
                                                                          that boundary.
erage: which seconds of play the cameras jointly show is not
                                                                             Output rates. Coverage is games with a given output over
observable here.
                                                                          a stated denominator; we report both scheduled games (28
    Rotation null. To ask whether the long gaps of a court’s
                                                                          for the weekend, 13 for day 2) and operationally represented
cameras coincide, we compare the observed court-level G6
                                                                          games (27: 15 on day 1, entering by at least one per-game
with a null in which the arrival trace of every identifier but
                                                                          stream, plus the 12 day-2 games entering by public pages); the
one is rotated by an independent random offset. In the block
                                                                          scheduled denominator is primary, and the two day-specific
form each trace is rotated inside each ten-minute block of P
                                                                          inclusion rules are as stated here. Finals yield is published
separately (offset uniform between 30 s and the block length
                                                                          finals over captured sheet photographs. Clip rate is clips over
less 30 s, wrapping within the block), which keeps each identi-
                                                                          represented game-hours, where a represented game-hour is
fier’s presence and its slow variation in place; in the full form
                                                                          the nominal one-hour slot of a game with a page; it measures
it is rotated around the whole period (offset between 120 s and
                                                                          output density over the covered schedule, not sustained pro-
|P | − 120 s). Offsets are continuous, statistics are computed
                                                                          cessing throughput, and with hourly slots it coincides with
on the rotated arrival times, and each null has 2,000 draws.
                                                                          clips per represented game. Each rate names its numerator and
Block rotation preserves block-level activity rather than exact
                                                                          denominator in Table 8, and Table 1 collects the observation
within-block presence, and rotation still removes shared varia-
                                                                          units, exposures and anchors of the paper’s main quantities.
tion faster than the block, so the null is a descriptive reference
for alignment, not an identification of mechanism or a model
                                                                          5     Results
of independent cameras.
    Publication latency. Game clocks are not recorded, so                 5.1    Day 1: listing almost continuously, yet under half of
latency is anchored on the game’s scheduled slot start, which                    real time
is public and exact. Writing S for the scheduled start, E for the         Liveness view. Inside spans, playlists listed new video in
unobserved actual game end and P for recorded publication,                99.3% of ten-second windows (3,146 of 3,168; Table 2). Away
we measure P − S; the game-end-relative lag P − E = (P −                  from the starts and ends of identifiers no stream had two
S)−(E −S) would need game clocks, which were unavailable                  consecutive empty windows, and the figure stays between
in this deployment. Latency is reported per publication set               99.1% and 99.4% for all ten whole-second alignments of the
(one per page); the distinct-game view, counting each game                window grid. Over the scheduled population, which adds
once at its first recorded availability, is given alongside it.           the 24 camera-minutes on Court 3 with no listing identifier,
    NRT highlights. A highlight set is session-level near-real-           it is 95.0% of windows and 95.7% of camera-minutes. The
time when its system-recorded public-availability time pre-               scheduled view thus exposes 24 missing camera-minutes while
cedes the session cutoff, defined as the scheduled end of the             scoring the remaining exposure as almost continuously live.
day’s final game slot: 15:00 on day 2, since the last slot opens              Delivery view. Over the same 528 stream-minutes the


                                                                      5
Table 2: Day 1’s main observation period under binary liveness and                                                                 Court 1         Court 2      Court 3       3 streams
under delivery measures, for both populations. Six of the 22 empty                                         1.25




                                                                                DMR (3-min mean)
conditional windows lie in the first or last minute of an identifier that
began or ended inside the period.                                                                          1.00

                                                                                                           0.75
                                             conditional scheduled
    Camera- or stream-minutes                      528          552                                        0.50
    Wall-clock time (s)                         31,680       33,120
    Ten-second windows                           3,168        3,312                                        0.25
      of which empty                                22          166                                                                                                       ramp-down
                                                                                                           0.00
    Windows with new video, C10,0+               99.3%      95.0%
                                                                                                                     8




                                                                                                           streams
    Minutes with new video                        100%      95.7%
    Court-minutes with new video               100% (207 of 207)                                                     4
    Windows with ≥ 2 s of video                  92.2%     88.2%                                                     0
    Windows with ≥ 5 s of video                  43.5%     41.6%                                                         0                     20          40           60
    Windows with ≥ 9 s of video                   7.0%      6.7%                                                                            minutes since 13:38 local time
    Media listed (s)                                15,381
    DMR                                            0.49      0.46               Figure 3: Day 1: DMR per court over the trace (top; three-minute
                                                                                mean) and number of stream identifiers listing in each minute (bot-
Table 3: Per-identifier ledger for day 1’s main observation period.             tom). Markers: the three streams that kept running, per minute.
Span in whole minutes; deficit is span minus listed media; G6 is the            Listing sits near one half for over an hour and reaches 1 within min-
share of time in arrival gaps of 6 s or more. C3-n is the identifier            utes once streams are switched off (shaded).
that began at 14:38. Media is rounded per row; totals use unrounded
values.                                                                                                                                                   1.0
                                                                                cumulative deficit (min)

                                                                                                           60
                                                                                                                                                          0.8
         span      media     deficit empty gap p50/
                                                                                                                                        d
 Stream (min)        (s) DMR (min) win. p90 (s)                     G6                                                                te
                                                                                                           40                      lis                    0.6




                                                                                                                                                    CDF
                                                                                                                               g
 C1-a         69    1,734    0.42     40.1        3       3/6   25.4%                                                        in
                                                                                                                           th
                                                                                                                         no                               0.4
 C1-b         69    2,942    0.71     20.0        1       2/4    4.3%
 C2-a         69    1,668    0.40     41.2        3       3/6   28.2%                                      20
 C2-b         69    1,764    0.43     39.6        2       3/6   24.0%                                                                                     0.2
 C2-c         69    1,664    0.40     41.3        3       3/6   27.5%
                                                                                                               0                                          0.0
 C3-a         69    2,619    0.63     25.3        1       2/4    4.4%
                                                                                                                     0   20 40 60                              0   3   6    9 12
 C3-b         45    1,079    0.40     27.0        1       3/6   25.3%
 C3-c         60    1,617    0.45     33.1        4       3/5   20.2%                                                minutes since 13:38                     gap between arrivals (s)
 C3-n          9      294    0.54      4.1        4       2/5   16.6%
                                                                                Figure 4: Day 1. Left: cumulative deficit Bs (t) of the six identi-
 Court 1     138 4,676       0.56 60.1            4       3/5   14.8%           fiers that listed throughout the main period; the dashed diagonal is a
 Court 2     207 5,096       0.41 122.1           8       3/6   26.6%           playlist that lists nothing. Right: distribution of gaps between con-
 Court 3     183 5,609       0.51 89.5           10       3/5   15.3%           secutive arrivals of the same stream, pooled over the nine identifiers,
 All         528 15,381      0.49 271.7          22       3/5   19.6%           in whole seconds (9,785 gaps).

playlists listed 15,381 s of media in 31,680 s, a DMR of 0.49                   and 14:54 with their deficits outstanding. Whether the un-
(median over stream-minutes 0.45; 10th and 90th percentiles                     listed media was never sent, was dropped, or remained queued
0.31 and 0.70); over the scheduled population it is 0.46. In                    upstream cannot be seen from the playlist, so this is an unre-
60.2% of stream-minutes the playlist advanced by less than                      covered media-time deficit over the observed interval and not
half a minute, and in 1.9% by at least 54 s. The same ten-                      a statement about permanent loss.
second windows show the contrast as τ rises: 99.3% held                            Arrival structure. In the three-minute late ramp-down
some video, 92.2% at least 2 s, 43.5% at least 5 s and 7.0% at                  interval (Section 5.2), three streams listed about 2.0 s of media
least 9 s. The level was stable for over an hour (Figure 3) and                 every 2 s: the median gap was 2 s, the 90th percentile 3 s, and
differed by identifier, from 0.40 to 0.71 (Table 3).                            no gap reached 4 s. In P , arrivals were both slower and smaller:
   The deficit was not recovered within the trace. A playlist                   the median gap was 3 s and the median arrival carried 1.3 s of
that lists media late but completely would show DMR below                       media. The tail grew most: the 90th-percentile gap was 5 s,
1 followed by DMR above 1. The six identifiers that listed                      the 99th 9 s and the longest 20 s. Gaps of 6 s or more, absent
throughout P instead accumulated deficits of 20 to 41 minutes                   in the reference, numbered 837 and took 19.6% of the time
on near-straight trajectories (Figure 4); four of them had no                   (G6 ); gaps of 11 s or more numbered 55 and took 2.3%. Only
minute above real time, and the largest single-minute recovery                  two of the 837 contained an interval between polls longer
was 12 s. During the ramp-down the highest minute of any                        than 2 s, and timestamping arrivals at response completion
stream was 1.23, and the last streams ended between 14:52                       gives G6 = 19.5%. The choice of threshold matters at this


                                                                            6
Table 4: Day 1 ramp-down. Streams: identifiers with at least one           Table 5: Arrivals per court in day 1’s main observation period: one
arrival in the minute. DMR per minute of the three streams that kept       stream against the union of the court’s streams. Rotation null in block
running, and the mean over all streams listing.                            form, 2,000 draws; the full form is given in the text. S: capped media
                                                                           share over 414 ten-second windows.
        Local time     streams C1-b C3-a C3-n          all
                                                                                                                 Court 1     Court 2   Court 3
        14:39–14:46       7      0.63   0.62    0.58   0.49
        14:47             6      0.92   0.83    0.81   0.64                 Cameras / stream identifiers           2/2        3/3        3/4
        14:48             6      0.83   1.12    0.82   0.66                 Gap p50 / p90, one stream (s)          3/5        3/6        3/5
        14:49             4      1.16   1.00    1.23   1.00                 Gap p50 / p90, union (s)               1/3        1/2        1/2
        14:50             4      1.09   1.02    1.02   0.84                 Longest gap, union (s)                  12         11         12
        14:51             3      1.02   0.97    0.97   0.99                 Windows with no arrival, union          0          0          0
                                                                            G6 , one stream (pooled)            14.8%    26.6% 15.3%
resolution: gaps of a nominal 5 s straddle a 5.0 s cut, so we do            G6 , best single identifier         4.3%     24.0%     4.4%
not use one. Under-advancement was spread across frequent                   G6 , union (number of gaps)       2.1% (12) 1.3% (7) 1.6% (8)
short gaps and smaller arrivals, not concentrated in a few long               block null, mean                   0.5%     0.3%     0.2%
outages.                                                                      block null, 95% range             0–1.1    0–0.8    0–1.0
   Stored streams. Day 1’s per-game streams give a figure for               All listing streams in a gap ≥ 6 s 2.5%       4.2%     2.5%
all 15 games on the separate archive-ratio observable. They                 S, best single identifier              0.69       0.42       0.62
stored 575.1 minutes over 1,678 minutes between stream start                S, best identifier per window          0.72       0.58       0.70
and end, a pooled archive ratio of 0.34 (median 0.33, range
0.11–0.96). These streams add a processing hop and include                 and G6 fell from 13.8% (22 gaps) to zero.
time before and after play. For the 17 per-game streams whose                 The network tests are consistent with a constrained uplink:
lifetime overlapped the playlist trace, the media they listed              the six sustained uploads averaged between 0.7 and 4.7 Mbit/s,
over the common interval, observed by the same recorder with               49% of their seconds passed no bytes, and median latency
polls kept outside the camera-stream counts of Section 3, was              before upload was 206 ms; they do not measure the venue’s
a median of 0.80 of what their source camera stream listed                 aggregate capacity. The wind-down was single and unplanned,
(interquartile range 0.79–0.84, range 0.26–1.06), so they are              with the venue network uninstrumented and games ending
not replicas of the camera streams. In the stored video the                as streams were switched off, so this is a matched-identifier
median frame rate was 29.5 frames per second and timestamp                 observational comparison, not a controlled load experiment:
gaps amounted to 2.0% of its duration (690 s of 575.1 min):                the within-identifier change is consistent with relief of a con-
the stored recordings do not show a reduction in nominal frame             straint the streams shared, whose location is unresolved, and
rate of anything like the size of the media-time shortfall. The            the late ramp-down interval [14:49, 14:52), in which the listing
archive ratio derives from the same camera streams through                 population was still falling, serves as the reduced-concurrency
further processing; we read it as context that is suggestive, not          observational reference.
demonstrative, that under-delivery extended beyond the traced
                                                                           5.3   Day 1: court unions cut long-gap exposure, residual
69 minutes, and not as an estimate of DMR.
                                                                                 alignment above rotation
5.2   Day 1: matched streams reached real time as concur-                  Each court had two or three cameras on the same network.
      rent listings fell                                                   On the union of a court’s arrivals, G6 fell from 15–27% for
Seven identifiers listed in every minute from 14:39 to 14:46;              one stream to 1.3–2.1% (Table 5), and the 90th-percentile
six in 14:47 and 14:48, four in 14:49 and 14:50, and three in              gap from 5–6 s to 2–3 s. Against the best single identifier of
14:51 (Table 4). These counts are read from the playlists and              each court the gain is smaller on the two courts that had one
are not a direct record of how many phones were sending. The               strong stream: 4.3% to 2.1% on Court 1, 24.0% to 1.3% on
three streams that kept running stopped listing between 14:52              Court 2 and 4.4% to 1.6% on Court 3. One-stream values are
and 14:54.                                                                 taken inside spans and union values over the whole period,
   A within-stream comparison removes the change in com-                   so the union also absorbs the minutes on Court 3 with one
position. Over the eight seven-stream minutes [14:39, 14:47)               identifier fewer. Pooled over courts, G4 , G6 , G9 and G11
the three streams listed 0.63, 0.62 and 0.58 of real time (0.61            were 48.2%, 19.6%, 5.3% and 2.3% for one stream and 6.2%,
pooled; 480 s and 161–177 arrivals each). Over [14:49, 14:52),             1.7%, 0.6% and 0.4% for the union. The three unions together
with four, four and three streams listing, they listed 1.09, 1.00          had 27 gaps of 6 s or more. No ten-second window on any
and 1.07 (1.05 pooled; 180 s and 84–88 arrivals each), and                 court was without an arrival, and every one of the 207 court-
in the single three-stream minute 1.02, 0.97 and 0.97. The                 minutes contained new video. Intersecting the gap intervals
lowest minute of any of the three in the later interval (0.97)             directly on a one-second grid, every listing stream of a court
exceeds the highest minute any of them had in the earlier one              was simultaneously inside one of its own gaps of 6 s or more
(0.89); the two transition minutes, in which streams were be-              for 2.5%, 4.2% and 2.5% of the period; these one-second-
ing switched off, are not used. Their arrival process changed              grid occupancies use the whole period as denominator, not
with it: the 90th- and 99th-percentile gaps fell from 4 and 10 s           the interarrival exposure of G6 , so they do not reconcile with
to 3 and 3 s, the median arrival grew from 1.6 to 2.0 s of media,          Table 5 by inclusion-exclusion, and union long-gap occupancy


                                                                       7
Table 6: Day-2 delivery by stream class, from the day’s 350,493             10:00 C1
playlist polls (1.0% non-200 responses excluded). DMRpl is the              10:00 C2             no clips published
pooled ratio of class totals; DMRmd the per-identifier median;              10:00 C3
p50/p99 are arrival-gap percentiles; G6 the share of pooled inter-          11:00 C1
arrival exposure in gaps of at least 6 s, at about two-second polling       11:00 C2
resolution.                                                                 11:00 C3
                                                                            12:00 C1
                       n   hrs DMRpl DMRmd p50/p99 (s)         G6           12:00 C2

  cameras (court-long) 11 29.7    0.99     1.00     2.0/3.9 0.8%            12:00 C3
  per-game (relay)     35 30.6    0.88     1.00     2.0/7.0 12.9%           13:00 C2
  per-game (phone)      7 3.0     0.96     0.94     2.0/3.9 4.4%            13:00 C2
                                                                            13:00 C3                                          highlight set live
                                                                            14:00 C1                                          scheduled slot
and simultaneous membership in individual long gaps are
distinct quantities.                                                                   10:00   11:00   12:00      13:00   14:00    15:00       16:00
   Merging arrival processes shortens gaps whether or not the                                           local time (day 2)
streams are related, so the question is how the observed coin-
cidence compares with chance. Media volumes in ten-second                   Figure 5: Day 2’s operation. Each row is a public game page, with
windows showed little linear association between identifiers,               its scheduled hour shaded; a square marks the recorded moment the
on the same court (mean Pearson r = −0.01 over 7 pairs,                     page’s highlight set became publicly available. The cross marks the
range −0.07 to 0.06) as across courts (−0.04 over 21 pairs);                one page that received no clips. One 13:00 matchup has two pages.
a pair is eligible with at least ten minutes of common span,
which excludes the nine-minute identifier C3-n. Long-gap
occupancy in the union nevertheless exceeded the rotation                   spans total 76% of the 39 nominal scheduled camera-position-
reference. Against the block null the observed union G6 ex-                 hours, a scale comparison rather than measured schedule cov-
ceeded the null mean on every court (Table 5) and was reached               erage (Section 3). The per-game relay streams carry a heavier
by at most 1 of 2,000 draws; with five- or twenty-minute                    long-gap tail (12.9% pooled; class pooled DMR 0.88): it is
blocks, or with whole-second offsets that keep the polling                  concentrated, with 12 of the 35 relay streams above 10% while
lattice, by at most 2. These are empirical exceedance counts                the class median is 1.3%; despite it, all 13 pages’ public watch
under the specified temporal randomization, not significance                links appear in the operation log. The highlight results that fol-
tests of camera independence. Against the full-period null                  low are therefore reported alongside these delivery conditions,
the result is the same on Courts 1 and 2 (0 and 1 of 2,000                  and the table characterizes the deployment’s observable stream
draws); on Court 3, where identifiers come and go and full                  classes; which streams the production system consumed lies
rotation moves their absences, the null is wider (mean 0.4%,                inside the disclosure boundary.
95% range 0–1.7%) and 71 of 2,000 draws reached the ob-
served value. Our reading is descriptive: the streams of a court               Day 2 does not look like day 1: using the same per-identifier
sometimes have long gaps together, more than rotated copies                 median aggregation, day 1’s nine identifiers sit at 0.43 (pooled
of themselves would, and most of the time they do not.                      0.49) against day 2’s camera median of 1.00 (pooled 0.99),
   The last rows of Table 5 give the volume side. Taking                    so the contrast survives the choice of aggregation. The days
in each ten-second window whichever identifier of the court                 differ in instrument, cadence, duration and load, and day 2 ran
listed the most media yields a capped share S of 0.58 to 0.72,              with per-court relay republication and provisioned connectiv-
against 0.42 to 0.69 for the best single identifier; at one-minute          ity, so the two days read as contrasting operating conditions at
grain and without capping, the best identifier per court-minute             the same venue rather than a controlled before/after, and the
averaged a DMR of 0.62. This is an oracle choice made with                  data do not establish that the rig change caused the difference,
hindsight; switching delay and alignment between cameras                    which is exactly why output claims should be reported along-
were not measured. Whether the cameras list the same or                     side measured transport, as Table 6 does here. The records
different seconds of play, and hence how much of a game they                also separate the layers directly: the one page that received no
jointly hold, cannot be decided without capture timestamps.                 clips had all three of its page-associated angles live at every
                                                                            one of its slot’s 46 recorded snapshots (Section 5.5), so posi-
5.4 Day 2: delivery under the revised rig                                   tive status at every recorded snapshot of the page-associated
Table 6 gives day 2’s delivery in the terms of Section 4. Cam-              angles did not guarantee a published highlight set; the minute
era streams advanced at a per-identifier median whole-span                  sampling is too coarse to rule out trouble between snapshots.
DMR of 1.00 and a pooled DMR of 0.99, with the 10th-                        The per-game highlight product ran for the first time on day 2
percentile identifier at 0.99, a 99th-percentile arrival gap of             (Section 3), so the highlight results describe one day under the
3.9 s, 0.8% of pooled interarrival exposure in long gaps, and               delivery conditions of Table 6. Day 1 establishes that playlist
frame probes (1,925 over the day) decoding at a median of 30.0              liveness can conceal substantial under-advancement; day 2
frames per second; the 11 camera-stream identifiers exceed                  measures playlist advancement under the revised deployment
the nine camera positions because a restarted stream appears                and separately accounts for the public highlight sets, their
under a new identifier, as on day 1. The observed camera                    recorded availability and their coverage of the schedule.


                                                                        8
Table 7: The full publication ledger of day 2, one row per public page,                             Day 1                               Day 2
ordered by recorded availability. Lag is minutes from scheduled slot
start; clips are publication instances on that page, each also rendered       10 AM       87–32                38–22          22–52
in portrait; durations count each clip once. The two 1 PM Court 2
rows are the duplicated matchup (same game, two pages). The                                         60–45      59–23                    15–65        42–30
                                                                              11 AM
scheduled 1 PM Court 1 game has no page: it was not played as
scheduled.
                                                                              12 PM       71–42                 63–9                                 53–14

      slot      court      clips   clip s set live    lag (min)
                                                                               1 PM                            44–22          50–40     35–6
      10 AM     C3           36    209.0   12:04:16       124.3
      10 AM     C1           25    145.2   12:05:24       125.4                2 PM       90–45      79–8      46–40
      11 AM     C3           37    214.9   12:15:29        75.5
      11 AM     C2           23    133.7   12:33:23        93.4                            C1         C2         C3            C1        C2           C3
      11 AM     C1           41    238.7   12:44:34       104.6
      12 PM     C3           17     98.9   13:07:06        67.1               Figure 6: Published finals on the public board, by slot and court as
      12 PM     C2           20    116.1   13:11:37        71.6               the board records them. Shaded cells carry a published final score;
      12 PM     C1           28    162.5   13:19:23        79.4               empty cells are games streamed (or scheduled) without a published
      1 PM      C2 (a)        8     46.5   13:30:19        30.3               final on the board. Day 2’s final slot had one game.
      1 PM      C2 (b)        2     11.6   14:10:14        70.2
      1 PM      C3           18    104.6   14:18:16        78.3                                 median 29.5
      2 PM      C1           38    221.3   14:45:20        45.3                                                         Phelps 79–8 Fund-A-Mental Hoops
                                                                                                                Get Shook 87–32 Fund-A-Mental Hoops
      10 AM     C2            0        0   (none)             –
                                                                                                               Phelps 63–9 MN Hoopers
      total     13 pages    293 1,703                                                                        Phelps 65–15 Hurricanes
                                                                                                           Get Shook 90–45 Grizzlies
                                                                                                      Columbia Heights 53–14 MN Hoopers
5.5 Day 2: near-real-time highlights, page by page
                                                                                                    Phelps 59–23 MN Hoopers
Table 7 is the day’s complete page ledger, and the rest of this                                   Phelps 52–22 PHC Brotherhood
section reads it, game-level result first: 11 of 13 scheduled                                   Get Shook 71–42 PHC Brotherhood
                                                                                                Central 35–6 Hurricanes
games received a highlight set before the 15:00 session
                                                                                           Columbia Heights 44–22 Phelps
cutoff, meeting the NRT highlights criterion of Section 4.                              Columbia Heights 38–22 Grizzlies
Counting distinct scheduled games at their first recorded set,                          Columbia Heights 60–45 Central
2 of 13 were within 60 minutes of slot start, 7 of 13 within 90                       Central 42–30 MN Hoopers
and 9 of 13 within 120 (Table 8), and the median first-set lag                       Phelps 50–40 Next Gen                                   day 1
                                                                                    Next Gen 46–40 Columbia Heights                          day 2
over the 11 receiving games is 78 minutes.
   At the set level, the first set’s recorded availability was                0         20          40     60      80                  100
12:04:16 and the last 14:45:20 (Figure 5), so all 12 timed sets                                   final margin (points)
precede the cutoff, the last by about 15 minutes, at a median
lag of 77 minutes from slot start (range 30–125, n=12); two                   Figure 7: The 16 published finals of the weekend, ordered by final
sets were within 60 minutes, eight within 90 and ten within                   margin, with teams and scores as the board publishes them.
120. The distribution has structure: the two opening-slot sets
had the longest lags, 124 and 125 minutes, where the criterion                page’s set, anchored on the scheduled slot start. The page that
allows the opening slot just under 300, and the ten later sets                received no clips stays in the denominator: the operation log
ranged from 30 to 105 minutes, with the last slot’s set at 45.                records all three of its page-associated angles live at each of
The recorded lags varied with slot order; actual game durations               its 46 slot snapshots, so the game is represented by a page but
were unobserved.                                                              has no recorded highlight set.
   The recorded payload comprises 293 clips: 1,703 s (28.4
minutes) of highlight video, a mean of 5.8 s per clip, a per-                 5.6    Published results and recap films
page median of 23 clips (range 0–41), every clip rendered in                  The public record extended beyond the highlight pages: a
both landscape and portrait. The 13 pages represent 12 of                     board carried 16 published finals across the weekend, and two
the 13 scheduled games; the 13th game was not played as                       recap films presented game footage and the published scores
scheduled, and 11 of the 12 represented games got at least one                on later horizons.
clip. Clips are counted as publication instances per page: the                   The board gives the event a second class of output, the game
duplicated matchup’s two pages carry 8 and 2 clips, whether                   results: 16 published finals, 10 for day 1’s 15 represented
any underlying clip appears on both is not recorded, and we                   games and 6 for day 2’s 12 (Figure 6); 16 of 28 scheduled
therefore make no distinct-clip claim: the count this paper                   games (57%) and 16 of 27 operationally represented games
relies on is 293 publication instances. Durations are counted                 (59%) have a final, and 11 represented games have none. The
once per clip, not once per orientation.                                      16 entries name 16 distinct matchups, matched to represented
   Timing claims are set-level under the record semantics of                  games by day, court and slot as the board records them; the
Section 3 and Table 1: they assert recorded availability of each              coverage figures inherit that mapping. The weekend’s 16


                                                                          9
published finals and 25 captured sheet photographs give an              Table 8: Output rates, with derivations. The clip and lag rows
aggregate ratio of 0.64 finals per photograph; photographs and          are day 2 (the day with the full highlight publication ledger); the
games need not correspond one to one, so the ratio describes            finals rows are the weekend. Clip rates are output density over the
                                                                        represented schedule, not sustained processing throughput.
this weekend’s capture practice.
   Publication of the record reached into the measured day.
                                                                            rate                                 value derivation
Five of day 2’s six finals carry recorded publication times:
                                                                            clips per represented game-hour        24.4   293/12 slots
two precede the 15:00 session cutoff (14:22 and 14:38), three
                                                                            clip min. per game-hour                 2.4   28.4/12
follow it at 16:50, and one is untimed, so between two and                  scheduled games represented            92%    12/13
three of the six were available before the cutoff; the complete             scheduled games with clips             85%    11/13
weekend board was thus available only after the cutoff. On                  represented games with clips           92%    11/12
                                                                            lag median, sets                    77 min    n=12 pages
day 1, nine finals were in the published record by that evening,            lag median, distinct games          78 min    n=11, first set
when the day-1 film closed on a scores board (authors’ records,             lag after the opening slot      30–105 min    n=10 sets
approximate); the tenth was published during the weekend,                   sets within 60/90/120 min            2/8/10   of 12, lag ≤ cut
and the board with all 16 published finals closes the weekend               games’ first set in 60/90/120         2/7/9   of 13 scheduled
                                                                            timed sets before cutoff           12 of 12   14:45 < 15:00
film (below).
   The board’s contents are reported as published: a median fi-             finals per sheet photograph           0.64    16/25
                                                                            scheduled games with a final          57%     16/28
nal margin of 29.5 points (range 6–71, with two games decided               represented games with a final        59%     16/27 (15+12)
by ten points or fewer), 1,349 points across the 16 finals, and             day-2 finals recorded pre-cutoff     2 of 6   3 after; 1 untimed
finals on every slot and every court of the weekend (by court 5,
4 and 7; by slot 3, 4, 3, 3 and 3 from 10 AM; Figures 6 and 7).         three continuing identifiers approached or exceeded real-time
Slots, courts and day attribution are as the board records them         advancement minutes later, during the ramp-down. Between
(the days did not follow the pre-published schedule exactly;            “up” and “down” there was a stable state, held for over an hour,
Section 5.5), and the sheet-to-board correspondence was not             in which playlists advanced at about half of real time. Binary
independently audited.                                                  liveness alone conceals the magnitude of under-advancement;
   The two recap films sit on the next horizons out, reported           windowed continuity at a higher threshold exposes it, and
at the level a viewer of the public films sees. By the authors’         DMR does with one number per stream-minute.
approximate records, a 76-second film of day 1, set to music               Gap structure distinguishes forms of partial advance-
and spanning four of its games with 20 plays, three slow-               ment. The same DMR could come from one long outage or
motion replays and a closing scores board, was public that              a thousand short gaps. On day 1 it was the latter: gaps of
evening, and a combined weekend film followed within hours              a few seconds, with a 99th percentile of 9 s. That structure
of the weekend’s last stream: 76 seconds, opening on a three-           is why binary liveness stayed near 100%, and the short gaps
clip cold open, then a twelve-clip grid wall spanning twelve            and their limited observed alignment are why the union of a
day-2 games and six game blocks with 18 plays, with no slow-            court’s streams has much shorter gaps, since short gaps on
motion replays, closing on the board of all 16 published finals;        two streams seldom overlap even when the streams share a
the film shows distinct plays identified on screen with day-2           constraint. A deployment with the same DMR and long si-
games, while the closing board covers both days. The wall’s             multaneous outages would gain far less from a second camera.
twelve-game count is read from the film’s visible labels and            Reporting gap occupancy with DMR separates the two cases.
is one more than the eleven games whose pages carry clips;                 Cameras as complementary arrival processes. Multiple
the correspondence between film games and page games was                cameras are normally justified by viewing angle. Here the
not audited, so the page ledger of Table 7 is complete for              streams of a court also behaved as partially complementary
pages rather than for every public clip appearance. Film go-            arrival processes over a shared delivery environment whose
live times come from the authors’ approximate records and               behavior is consistent with a common constraint. For view-
sit outside the measured claims of Sections 5.5 and 5.7; the            ing, selection between cameras could follow delivery as well
on-screen structure is read from the public films.                      as content. For recording and analysis, video from several
                                                                        cameras could in principle be combined to hold more of a
5.7 Rate analysis
                                                                        game than one stream does, but our logs cannot say how much:
Table 8 collects the output rates, each with its numerator and          that needs capture timestamps carried through the delivery
denominator; read with Tables 6 and 7, it is the deployment’s           path, the single change that would most improve what can be
output-side summary. Day 1 measured playlist-side media                 measured.
advancement; this table measures what day 2 shipped, as                    The layer above availability is measurable without dis-
density figures over one day’s schedule rather than sustained-          closure. Every output-side number in this paper comes from
throughput measurements.                                                playlist traces, an operation log, publication records, the pub-
                                                                        lic pages and films, with film timing and the weekend photo-
6   Discussion                                                          graph count from the authors’ records, and none of it required
Partial delivery is a distinct operating state. Day 1 exhibited         knowing how the production system works. The reporting
sustained partial playlist advancement despite high binary              conventions that make the numbers checkable are the paper’s
liveness. Playlists listed new video every few seconds, and the         method: a stated observation unit (game, page or publica-


                                                                   10
tion set); a stated exposure denominator (scheduled games,               concurrent listings fell, and long arrival gaps seldom coincided
represented games or span-hours); stated timestamp seman-                across the streams of a court, though more often than rotated
tics (here, system-recorded public availability); a public ref-          copies of the same traces would give. One day later, under a
erence time (the scheduled slot start) and a named session               revised rig whose camera streams advanced at a median logger-
cutoff; explicit missingness (the absent page, the zero-clip             reported ratio of 1.00 within observed spans, the deployment
page, the untimed final); delivery metrics underneath, with              met the session-level near-real-time highlights criterion for 11
their aggregation and sampling limits; and a declared verifi-            of 13 scheduled games, on public pages representing 12, with
cation boundary between vendor-recorded and independently                first recorded sets within 90 minutes of scheduled start for
observed outcomes. Table 7 is the resulting ledger printed in            seven; all 12 nonempty page sets had system-recorded public-
full, and it permits independent recalculation of the highlight          availability times before the 15:00 cutoff, at a median of 77
counts, scheduled-start lags and schedule-based publication              minutes from slot start, and their publication records contain
rates; the delivery results are traceable to retained records but        293 branded clip instances, each in landscape and portrait.
are not reproducible from the paper alone, and independent               Separately, a public board carried 16 published finals for the
verification would need external polling. Anchoring on the               weekend from the league’s courtside scoresheets, and recap
published schedule and defining session-level NRT against a              films followed, the second closing on all 16 within the week-
named scheduled cutoff completes the convention: its inputs              end. Availability is not delivery, and delivery is not the product.
are recorded quantities, no recorded game clock is needed,               Delivered Media Ratio, gap occupancy, the cumulative-deficit
and read with the fixed-threshold lag profile of Table 8 it is a         trajectory and court-level continuity exposed the first differ-
checkable reporting convention for deployments with a pub-               ence from playlist logs alone; the per-page ledger, output rates
lished session schedule. On day 2 the highlight sets preceded            and a named session cutoff exposed the second from publi-
the cutoff while the finals and the films completed on longer            cation records and public pages, with the production method
horizons, a difference the convention makes visible. Under               closed throughout. We propose that both reporting sets be
these conventions a vendor can demonstrate capability, in vol-           adopted for live video deployments alongside availability.
ume, latency, coverage of the published record and form factor,
while the method stays closed.                                           Statements
   Reporting recommendation. For the delivery layer of a                 Ethics. The footage shows minors at a league event that was
live multi-camera deployment we suggest reporting, along-                streamed publicly by arrangement with the league. This paper
side liveness: DMR per stream and its distribution; arrival-             reports aggregate delivery measurements, output counts and
gap percentiles and gap occupancy at thresholds set between              published finals; no player and no venue is named, and the
polling steps; windowed continuity at more than one τ ; the              frames in Figure 2 are blurred over all people. Team names
cumulative-deficit trajectory; union arrival-gap statistics for a        and final scores appear exactly as the league’s public board
court’s streams with a rotation null, and separately defined ora-        publishes them, and nothing is reported from the scorekeeper
cle volume shares such as S, since media-time DMR does not               sheets beyond those finals. Data availability. The complete
aggregate across overlapping cameras without double count-               per-page highlight ledger appears as Table 7; the public pages,
ing; a per-identifier ledger with conditional and scheduled pop-         board and films are the published artifacts. The underlying
ulations; and the same statistics at reduced concurrency as the          operational records are proprietary and available on request
reference. These statistics can be computed from playlist ob-            at support@sportsvision.ai. Competing interests.
servations, with stream-to-court mappings and scheduled expo-            The authors are employees of Sports Vision, Inc., which op-
sure supplied where required. For the highlights layer we sug-           erates the streaming service and production system studied.
gest the output-side set above: the full per-page ledger, rates          Use of AI tools. AI tools were used in data processing and in
with named numerators and denominators, latency against a                preparing the manuscript; the authors reviewed all content.
public anchor, and a named session cutoff. An external replica-
tion of the timing claims would poll the public pages directly;          References
capture timestamps carried through the delivery path would                [1] Bolun Wang, Xinyi Zhang, Gang Wang, Haitao Zheng, and Ben Y. Zhao.
most extend the delivery-side analysis, and clip-quality ground               Anatomy of a personalized livestreaming system. In Proceedings of the
truth and viewer studies are the natural next step. The study                 2016 Internet Measurement Conference (IMC), pages 485–498, 2016.
                                                                              doi: 10.1145/2987443.2987453.
covers one weekend at one venue on one platform, and the
                                                                          [2] Matti Siekkinen, Enrico Masala, and Teemu Kämäräinen. A first look
protocol is intended for deployments that expose comparable                   at quality of mobile live streaming experience: the case of Periscope.
segmented-media playlists and publication records.                            In Proceedings of the 2016 Internet Measurement Conference (IMC),
                                                                              pages 477–483, 2016. doi: 10.1145/2987443.2987472.
7   Conclusion                                                            [3] Florin Dobrian, Vyas Sekar, Asad Awan, Ion Stoica, Dilip Joseph,
                                                                              Aditya Ganjam, Jibin Zhan, and Hui Zhang. Understanding the impact
At a real youth sports event, the live playlists of phone cam-                of video quality on user engagement. In Proceedings of the ACM
eras on three courts listed new video in 99.3% of ten-second                  SIGCOMM 2011 Conference, pages 362–373, 2011. doi: 10.1145/
windows inside their listing spans while advancing at 0.49 of                 2018436.2018478.
                                                                          [4] S. Shunmuga Krishnan and Ramesh K. Sitaraman. Video stream quality
real time; the shortfall was spread across frequent short gaps                impacts viewer behavior: Inferring causality using quasi-experimental
and smaller arrivals and was not recovered within the trace, the              designs. In Proceedings of the 2012 Internet Measurement Conference
three continuing streams reached real time within minutes as                  (IMC), pages 211–224, 2012. doi: 10.1145/2398776.2398799.


                                                                    11
 [5] Sai Varun Kodathala, Prashanth Pollishetty, and Jaylen Cargill. Prompt,
     probe, train, or annotate? Single-camera sports video understanding in
     amateur settings. arXiv:2609.28049, 2026.
 [6] Cong Zhang and Jiangchuan Liu. On crowdsourced interactive live
     streaming: a Twitch.tv-based measurement study. In Proceedings of
     the 25th ACM Workshop on Network and Operating Systems Support
     for Digital Audio and Video (NOSSDAV), pages 55–60, 2015. doi:
     10.1145/2736084.2736091.
 [7] Te-Yuan Huang, Ramesh Johari, Nick McKeown, Matthew Trunnell,
     and Mark Watson. A buffer-based approach to rate adaptation: Evidence
     from a large video streaming service. In Proceedings of the 2014
     ACM Conference on SIGCOMM, pages 187–198, 2014. doi: 10.1145/
     2619239.2626296.
 [8] Xiao Zhu, Subhabrata Sen, and Z. Morley Mao. Livelyzer: Analyzing
     the first-mile ingest performance of live video streaming. In Proceedings
     of the 12th ACM Multimedia Systems Conference (MMSys), pages 36–
     50, 2021. doi: 10.1145/3458305.3463375.
 [9] Roger Pantos and William May. HTTP Live Streaming. RFC 8216,
     RFC Editor, 2017.
[10] Ben Zhang, Xin Jin, Sylvia Ratnasamy, John Wawrzynek, and Ed-
     ward A. Lee. AWStream: Adaptive wide-area streaming analytics.
     In Proceedings of the 2018 Conference of the ACM Special Interest
     Group on Data Communication (SIGCOMM), pages 236–252, 2018.
     doi: 10.1145/3230543.3230554.
[11] Kuntai Du, Ahsan Pervaiz, Xin Yuan, Aakanksha Chowdhery, Qizheng
     Zhang, Henry Hoffmann, and Junchen Jiang. Server-driven video
     streaming for deep learning inference. In Proceedings of the ACM
     SIGCOMM 2020 Conference, pages 557–570, 2020. doi: 10.1145/
     3387514.3405887.
[12] Junchen Jiang, Ganesh Ananthanarayanan, Peter Bodik, Siddhartha Sen,
     and Ion Stoica. Chameleon: Scalable adaptation of video analytics.
     In Proceedings of the 2018 Conference of the ACM Special Interest
     Group on Data Communication (SIGCOMM), pages 253–266, 2018.
     doi: 10.1145/3230543.3230574.
[13] Yuanqi Li, Arthi Padmanabhan, Pengzhan Zhao, Yufei Wang, Guo-
     qing Harry Xu, and Ravi Netravali. Reducto: On-camera filtering
     for resource-efficient real-time video analytics. In Proceedings of
     the ACM SIGCOMM 2020 Conference, pages 359–376, 2020. doi:
     10.1145/3387514.3405874.
[14] Mengtian Li, Yu-Xiong Wang, and Deva Ramanan. Towards streaming
     perception. In Computer Vision – ECCV 2020, Lecture Notes in Com-
     puter Science, pages 473–488, 2020. doi: 10.1007/978-3-030-58536-5_
     28.
[15] Silvio Giancola, Mohieddine Amine, Tarek Dghaily, and Bernard
     Ghanem. SoccerNet: A scalable dataset for action spotting in soc-
     cer videos. In IEEE/CVF Conference on Computer Vision and Pattern
     Recognition Workshops (CVPRW), 2018. doi: 10.1109/CVPRW.2018.
     00223.
[16] Adrien Deliège, Anthony Cioppa, Silvio Giancola, Meisam J. Seika-
     vandi, Jacob V. Dueholm, Kamal Nasrollahi, Bernard Ghanem,
     Thomas B. Moeslund, and Marc Van Droogenbroeck. SoccerNet-v2:
     A dataset and benchmarks for holistic understanding of broadcast soc-
     cer videos. In IEEE/CVF Conference on Computer Vision and Pat-
     tern Recognition Workshops (CVPRW), pages 4503–4514, 2021. doi:
     10.1109/CVPRW53098.2021.00508.
[17] Dian Shao, Yue Zhao, Bo Dai, and Dahua Lin. FineGym: A hierarchical
     video dataset for fine-grained action understanding. In IEEE/CVF
     Conference on Computer Vision and Pattern Recognition (CVPR), pages
     2613–2622, 2020. doi: 10.1109/CVPR42600.2020.00269.
[18] Michele Merler, Khoi-Nguyen C. Mac, Dhiraj Joshi, Quoc-Bao Nguyen,
     Stephen Hammer, John Kent, Jinjun Xiong, Minh N. Do, John R. Smith,
     and Rogerio S. Feris. Automatic curation of sports highlights using
     multimodal excitement features. IEEE Transactions on Multimedia, 21
     (5):1147–1160, 2019. doi: 10.1109/TMM.2018.2876046.
[19] Xuan Bao and Romit Roy Choudhury. MoVi: Mobile phone based
     video highlights via collaborative sensing. In Proceedings of the 8th
     International Conference on Mobile Systems, Applications, and Services
     (MobiSys), pages 357–370, 2010. doi: 10.1145/1814433.1814468.




                                                                                 12
