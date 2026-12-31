<!-- source: library/preprints/arXiv/2026/2026 - StreamSoccer Event-Driven Memory for Streaming Soccer Commentary - Shao et al.pdf -->
<!-- item: https://arxiv.org/abs/2608.19723 -->
<!-- authors: Chenxi Shao; Bozhong Wang; Jiaxin Huang; Zhao Liu; Sunwei Zhu; Tianxin Hang; Gaoqi He; Yang Li; Changbo Wang -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-31; equations, tables and figures are NOT preserved - consult the PDF for those -->

# StreamSoccer: Event-Driven Memory for Streaming Soccer Commentary

                                         StreamSoccer: Event-Driven Memory for Streaming Soccer Commentary
                                                        Chenxi Shao1,2 Bozhong Wang2,3 Jiaxin Huang2 Zhao Liu2 Sunwei Zhu2
                                                                 Tianxin Hang2 Gaoqi He1 Yang Li1,* Changbo Wang1,*
                                                                                        1
                                                                                            East China Normal University, Shanghai, China
                                                                                    2
                                                                                        Migu Video Technology Co., Ltd., Shanghai, China
                                                                        3
                                                                            South China University of Technology, Guangzhou, Guangdong, China
arXiv:2608.19723v1 [cs.CV] 20 Aug 2026




                                         Figure 1: Completed-event context under a causal stream. The three paired examples compare StreamingVLM and StreamSoccer within one
                                         20-minute match segment selected to contain all three commentary tasks.
                                         Abstract                                                                    window, and historical-memory commentary, ranking first on
                                                                                                                     the current-event and historical-memory tracks and second
                                         Streaming video understanding requires models to causally                   on recent-window. Controlled ablations show that local com-
                                         update state as video arrives and organize growing history                  pleted events improve all tracks; the full system performs best
                                         into semantic units that can evolve, persist, and be recalled               on all three, with the largest additional gain on recent-window
                                         under bounded computation and memory. This challenge is                     commentary. Across 174 raw-video runs on 58 matches, per-
                                         especially pronounced in live soccer commentary, where a sys-               minute RTF p95 remains approximately 0.10–0.22 without
                                         tem must describe completed events, summarize recent play,                  sustained growth with match history. These results indicate
                                         recall earlier events, or remain silent using only information              that event memory supports streaming soccer commentary
                                         available before each utterance. We present StreamSoccer, an                across temporal scopes while controlling long-history compu-
                                         event-driven system that uses event memory as its intermediate              tation.
                                         representation. A fixed-budget active memory integrates the
                                         stream; completed event states are retained locally and consol-
                                         idated into retrievable historical records. A unified generator             1    Introduction
                                         uses current, recent, and historical context to produce three
                                         commentary modes, while a rule-assisted scheduler selects                   Streaming video understanding requires models to update their
                                         a mode or silence. Unlike general streaming video-language                  state continuously as video arrives and the future remains un-
                                         models that organize history around frames, visual tokens,                  observed, while retaining information useful for downstream
                                         or caches, and soccer-commentary methods that rely on pre-                  tasks under bounded computation and memory. This challenge
                                         defined clips or output timestamps, StreamSoccer explicitly                 is particularly acute in live soccer commentary: a system must
                                         models event lifecycles. We construct a three-track streaming               continuously understand an evolving match process and gen-
                                         soccer commentary dataset and layered evaluation protocol.                  erate commentary at appropriate moments across different
                                         At common reference anchors, StreamSoccer obtains CIDEr                     temporal scopes. Existing soccer-commentary methods typi-
                                         scores of 38.62, 23.96, and 17.39 on current-event, recent-                 cally rely on predefined video clips, given output timestamps,
                                           * Corresponding authors.
                                                                                                                     or offline full-video input, whereas general streaming video-
                                                                                                                     language models manage growing history by compressing


                                                                                                                 1

frames, visual tokens, or key–value caches. These approaches            pipeline with explicit observation cutoffs, source provenance,
offer strong video understanding and language generation, but           and match-disjoint splits.
usually do not treat an evolving semantic process as a state unit       (2) We introduce StreamSoccer, an event-driven streaming
that must be maintained continuously, closed upon completion,           soccer commentary system that uses event memory as its inter-
and reused later.                                                       mediate representation. It continuously updates fixed-budget
   This gap concerns not only the efficiency of history com-            active-event state, retains and consolidates completed event
pression, but also the unit around which a streaming system             memories, and supports unified commentary generation with
should organize its state. A semantic process in soccer often           recent context and historical retrieval, thereby organizing a
spans multiple consecutive video clips: its relevant visual in-         growing video history into reusable event-level states.
formation accumulates as play unfolds and can continue to               (3) We evaluate StreamSoccer under distinct settings that sep-
influence subsequent commentary after the process completes.            arately measure three-track commentary quality at common
Meanwhile, soccer commentary does not rely on a single                  reference anchors, the role of event memory, and long-history
temporal scale. Current-event commentary describes a just-              processing efficiency from raw-video input. StreamSoccer
completed event, recent-window commentary aggregates sev-               ranks first on current-event and historical-memory commen-
eral recent events, and historical-memory commentary recalls            tary and second on recent-window commentary; the complete
information formed earlier in the match. A suitable intermedi-          event-memory system performs best across all three tracks in
ate representation should therefore absorb new observations as          memory-scope ablations, while runtime efficiency shows no
an event develops, compress a variable-duration process into            sustained degradation as match history grows.
a fixed-budget state, form stable and reusable memory upon
completion, and support both recent retention and historical
retrieval. Event memory naturally matches these requirements:           2    Related Work
a state is activated and updated with an event, closed when
the event completes, and subsequently retained, consolidated,           Soccer Commentary and Captioning. The SoccerNet se-
and retrieved when needed. We therefore hypothesize that                ries established foundational tasks and datasets for soccer
event memory is an effective intermediate representation for            video understanding [4]. SoccerNet-Caption formulates com-
streaming soccer commentary.                                            mentary as timestamped dense video captioning, MatchTime
   Based on this hypothesis, we introduce StreamSoccer, an              improves video–text alignment, and GOAL provides a
event-driven streaming soccer commentary system. Stream-                knowledge-enhanced commentary benchmark [12, 13]. Time-
Soccer maintains a fixed-budget active event memory as the              Soccer, Towards Universal Soccer Video Understanding, and
match progresses and closes the current state as a completed            SoccerMaster further extend full-half modeling and soccer
event memory when an operational event ends. Recent com-                representation learning [15, 24, 26]. MatchAware conditions
pleted events remain compact latent context, while completed            generation on preceding events, while GameSight combines
memories can also be consolidated into retrievable textual              entity-aware visual reasoning with external statistics and an
records for later historical retrieval. A rule-assisted scheduler       evolving game state [8, 19]. These methods provide strong
selects current-event commentary, recent-window commen-                 domain data and models but are generally evaluated on pre-
tary, historical-memory commentary, or silence; once a com-             defined clips, reference timestamps, or offline long videos.
mentary mode is selected, a unified generator assembles the             StreamSoccer instead maintains event state, consolidates com-
event context required by that mode and produces the corre-             pleted events, and reuses them while operating along the match
sponding commentary. Through this activate–update–close–                timeline.
consolidate–retrieve event lifecycle, StreamSoccer transforms
a growing video history into fixed-budget states with explicit          Streaming Video-Language Models. Flash-VStream,
semantic roles.                                                         VideoStreaming, and StreamFormer support continuous
   To train and evaluate these capabilities, we construct three-        video processing through hierarchical compression, a fixed
track streaming commentary data from SoccerNet action an-               visual-token budget, and forward-only temporal modeling,
notations and MatchTime commentary [3, 16]. Every sample                respectively [14, 23, 27]. TimeChat-Online filters redundant
has an explicit observation cutoff and source-event prove-              visual tokens, while StreamingVLM maintains a compact
nance; data construction checks for future information and              key–value cache aligned with chunked streaming inference
uses match-disjoint splits. Evaluation separately examines              [22, 25]. VideoLLM-online converts offline temporal annota-
commentary quality at controlled output anchors, the use of             tions into streaming dialogue supervision, while StreamBridge
event memory and historical context, and runtime efficiency             augments offline Video-LLMs with compressed memory
from raw-video input.                                                   and proactive activation [2, 21]. These systems demonstrate
   Our contributions are threefold:                                     efficient continuous processing, but usually organize state as
(1) We formulate soccer commentary as a streaming gener-                task-agnostic frames, tokens, or compressed history rather
ation task in which each output may use only information                than around the evolution and lifecycle of soccer events.
observable before its emission time. The task comprises three
complementary tracks—current-event, recent-window, and                  Memory and Retrieval for Long Video Understanding.
historical-memory commentary—and is supported by a data                 MART uses recurrent memory for coherent multi-sentence


                                                                    2

Figure 2: Overview of StreamSoccer. Incoming clips are encoded as event tokens Et and update the active event state. When an event closes,
its completed memory Mjc supports current-event commentary, enters the Recent Event Buffer, and is converted into Historical Event Records.
The rule-assisted schedule selects a commentary mode or silence. For generation, selected latent states are projected into Zt , while retrieved
records Rt are provided as text.


video description, while MovieChat and MA-LMM compress                        • Recent-window commentary summarizes multiple re-
or write long visual histories into internal memory [5, 9, 18].                 cent match processes visible before the cutoff, capturing
VideoRAG retrieves external video content, and SoccerCom-                       short-horizon trends, sequences of attacks and defenses,
ment applies preconstructed multimodal memory and retrieval-                    or recurring patterns.
augmented prompting to soccer commentary [7, 10]. Their his-
                                                                              • Historical-memory commentary connects the current or
torical context is typically a generic internal state or a prebuilt
                                                                                recent match process with earlier match information that
corpus. In contrast, StreamSoccer derives retrievable event
                                                                                was formed and available before the cutoff, producing
records from completed memories in the current stream and
                                                                                commentary over a longer temporal scope.
reuses them as historical context once they become available.
                                                                             The three tracks share the same temporal-visibility con-
                                                                          straint but differ in the scope of history they require. This
3 Task Formulation: Streaming Soccer                                      definition does not prescribe a particular event partition, mem-
  Commentary                                                              ory representation, historical retrieval mechanism, or speaking
                                                                          scheduler.
Streaming soccer commentary is a generation task constrained
by temporal visibility. We represent a match as a temporally
ordered sequence of video clips C = {C1 , . . . , CT }, where             4     Method: StreamSoccer
the clip Ct arriving at step t covers the interval [st , et ]. At
decision step t, the system has an observation cutoff τt and              4.1    System Overview
may access only clips Cu satisfying eu ≤ τt , together with               As shown in Figure 2, the Vision Encoder and Clip Event
auxiliary information formed by that cutoff.                              Adapter map each incoming clip to fixed-budget event tokens
   Based on the match history visible by the cutoff, the system           Et . Online Event Update compares the arriving tokens with
emits one commentary sentence yt , or ∅ to remain silent. Fu-             the previous active memory, updates the ongoing state through
ture video, events that have not yet occurred, the final match            gated integration, and uses the State Selector to continue that
state, and any information formed after τt cannot be used                 state or initialize a new one. When a reset closes the previous
for the current output; using them in an input, conditioning              state, the completed event memory Mjc becomes available for
signal, or target constitutes future leakage. This visibility con-        current-event commentary and is retained in the Recent Event
straint applies to training samples, controlled evaluation, and           Buffer. Together, these operations implement the Streaming
continuous timeline execution.                                            Event Memory Encoder described next.
   We define three complementary tracks according to the                     The record branch converts completed event memories into
temporal scope of the commentary:                                         textual Historical Event Records for later retrieval. At each
                                                                          decision point, the rule-assisted schedule selects current-event,
   • Current-event commentary describes a just-completed
                                                                          recent-window, historical-memory commentary, or silence.
     match event, focusing on its local actions, development,
                                                                          For a non-silent mode, the Multi-Context Commentary Gen-
     and outcome.
                                                                          erator projects the required current and recent latent states


                                                                      3

through Pθ into the soft prefix Zt ; historical-memory com-             caption cj , followed by deterministic record assembly:
mentary additionally supplies the retrieved records Rt as text
                                                                          p cj | Pθ (Mjc ), xctx
                                                                                                 
to the language model. This separates compact latent context                                 j     ,
from textual historical context while retaining one generation                                 Rj = Assemble(metadataj , cj ) .
interface across the three commentary modes.                                                                                         (4)
                                                                        The fixed-length prefix keeps the language-model interface in-
4.2    Streaming Event Memory Encoder                                   dependent of the number of clips within an event. The caption
                                                                        cj summarizes the event’s actions, progression, and outcome,
For each incoming clip Ct , a frozen Qwen3-VL visual encoder            while structured metadata and source-event provenance are
produces visual tokens. The Clip Event Adapter compresses               populated deterministically. At event closure, Mjc immedi-
them with learnable queries into a fixed number of clip-level           ately enters the local event-memory buffer Bt ; in parallel, the
event tokens:                                                           record branch asynchronously completes caption generation,
                                                                        deterministic assembly, and storage, after which the ready Rj
       Vt = Fvis (Ct ),      Et = A(Vt ) ∈ RKm ×dm .         (1)        enters Lt for historical retrieval.
Here, Et [0] summarizes the current clip, while the remaining
tokens retain distributed event information. Before incorpo-            4.4    Multi-Context Commentary Generator
rating the clip, the Operational Transition Head compares
                                                                        The Multi-Context Commentary Generator shares the memory-
Et [0] with the previous active state Mt−1 and predicts the
                                                                        to-language projector Pθ , language model, and decoding pro-
operational-transition indicator bt .
                                                                        cess across the three tracks, while each track uses a track-
   When the clip continues the ongoing process, the memory
                                                                        specific context configuration. Let Btsel ⊆ Bt denote the se-
absorbs incremental information through slot-wise gating:
                                                                        lected local completed-event memories at time t, and let [· ; ·]
      ft = (1 − Gt ) ⊙ Mt−1 + Gt ⊙ U (Mt−1 , Et ).                      denote memory concatenation. The latent soft prefix is
      M                                                      (2)
                                                                                       (
Here, U denotes the candidate update after reading the current                           Pθ (Mjc ),         current-event,
                                                                                 Zt =                                             (5)
clip, and Gt controls the retention of existing information and                          Pθ [Mt ; Btsel ] , recent/historical.
the writing of new information in each memory slot. The state
always contains Km tokens, regardless of the number of clips            Current-event commentary uses the just-closed completed-
spanned by the process.                                                 event memory Mjc . Recent-window and historical-memory
   In addition to predicted transitions, a maximum event dura-          commentary concatenate the active event memory Mt with
tion Dmax provides a deterministic safeguard. Let ρt denote             selected local completed-event memories and compress them
this duration safeguard. The final reset signal and state transi-       with Pθ into a fixed-length soft prefix. Historical-memory com-
tion are                                                                mentary additionally serializes retrieved records Rt ⊆ Lt as
                                                                        prompt text, allowing the shared generator to combine current
  ρt = [dur(Mt−1 ) ≥ Dmax ],         rt = bt ∨ ρt ,                     and recent latent context with retrieved historical record text.
 Mt = (1 − rt )M
               ft + rt I(Et ),      Mjc ← Mt−1      if rt = 1.
                                                             (3)        4.5 Online Runtime and Rule-Assisted Schedul-
When rt = 1, Mt−1 is closed as the immutable completed-                     ing
event memory Mjc , and the initializer I uses the current clip
Et to establish the new Mt . The learned bt represents an op-           At decision step t, long-term retrieval filters Lt by tem-
erational transition, whereas ρt serves only as a deterministic         poral range and ranks eligible records with the LTM re-
duration safeguard. Training uses teacher-forced resets and             trieval query projection, returning the top-k records Rt .
excludes duration-safeguard positions from positive transition          Given the just-completed event, local memories, retrieved
supervision. At inference, resets are controlled jointly by the         records, and commentary cadence, a deterministic rule-
predicted bt and deterministic ρt . The remaining active state          assisted scheduler selects δt ∈ {silence, current-event,
is closed as the final completed-event memory at the end of             recent-window, historical-memory}.
the stream.                                                                Current-event mode requires a salient just-completed event
                                                                        and a satisfied cooldown; recent-window mode requires
                                                                        sufficient completed events and passes periodic and event-
4.3    Memory-to-Record Consolidation                                   proximity gates; historical-memory mode requires records
A completed-event memory Mjc encodes the visual develop-                that satisfy temporal, relevance, and cooldown conditions.
ment of an event in a compact latent form. Memory-to-Record             Otherwise, the system remains silent. When multiple modes
Consolidation maps it through the memory-to-language pro-               are eligible, a fixed priority selects one mode and its context
jector Pθ (·) to a fixed-length soft prefix. Conditioned on this        configuration; non-silent decisions invoke the Multi-Context
prefix and the minimal causally available match context xctx j
                                                                        Commentary Generator. The learned query projection only
at event closure, the language model generates an event-record          ranks historical candidates, whereas the rule-assisted policy
                                                                        determines speaking time, commentary mode, and context


                                                                    4

configuration. The scheduler uses fixed thresholds, priorities,           5.1    Experimental Setup
cooldowns, and queue parameters, while evaluation-specific
                                                                          Datasets and Splits. We construct three-track streaming soc-
interventions are defined by the experimental protocol.
                                                                          cer commentary data from SoccerNet action annotations and
                                                                          MatchTime commentary. The dataset contains 27,639 sam-
4.6    Training Objectives                                                ples: 15,189 current-event, 7,127 recent-window, and 5,323
StreamSoccer uses three training stages for event-memory                  historical-memory examples. Each sample has an explicit ob-
learning, memory-to-record consolidation, and multi-context               servation cutoff. The training, validation, and test splits con-
commentary generation. The visual encoder and pretrained                  tain 19,641, 4,209, and 3,789 samples, respectively, and are
language-model backbone remain frozen, with language-side                 match-disjoint.
adaptation implemented through LoRA [6].                                     SoccerNet provides human-annotated action timestamps but
   Stage 1 trains the Streaming Event Memory Encoder with                 not event intervals. We use deterministic football rules based
four complementary objectives:                                            on action categories and temporal order to organize consecu-
                                                                          tive clips into rule-derived operational events. Action-triggered
    LStage1 = αclip Lclip + αtr Ltr                                       event starts form positive operational-transition targets, while
                                                                (6)       within-event clips form negatives. To bound the duration of
                + αevt-act Levt-act + αevt-type Levt-type .
                                                                          a state, an active event is closed after 24 s and the next clip
Here, Lclip uses asymmetric loss [17] for sparse multi-label              initializes a new state. This duration safeguard limits state
action recognition on every clip, and Ltr uses focal binary               length and is not treated as a positive operational transition.
cross-entropy [11] for operational-transition prediction at                  Event-focused MatchTime descriptions are aligned to oper-
valid positions. Upon event completion, Levt-act uses focal               ational events by match, half, temporal proximity, and action
binary cross-entropy to supervise the multi-label action set,             compatibility, with each description assigned to at most one
while Levt-type uses cross-entropy for the coarse event type.             event. The aligned text and deterministic time, action, and
Duration-safeguard positions are masked from operational-                 event-type metadata form data-side reference records for three
transition supervision.                                                   commentary tracks: current-event targets rewrite an aligned
   Stage 2 trains the memory-to-language projector and                    description as post-event commentary; recent-window targets
language-model LoRA parameters to generate cj from Mjc .                  use only video and completed local events available before
Its autoregressive objective LStage2 is applied only to assistant         the observation cutoff; and historical-memory targets addition-
caption tokens.                                                           ally associate earlier eligible events from the same match and
   Stage 3 is initialized from the first two stages and optimizes         half. Data-side reference records are used only to construct
the trainable modules enabled in the reported configuration               supervision, whereas runtime event records are generated from
over all three commentary tracks. The task-balanced Lgen su-              completed event memory. Automated checks ensure that all
pervises commentary generation, while Lretain reuses the four             conditioning information is available before the observation
Stage 1 objectives to preserve event semantics. The memory-               cutoff and retain the corresponding source-event identifiers.
context objective Lroute supervises the required memory con-
text, Llocal ranks recent candidate events, and Lretr ranks               Evaluation Design. Common-anchor evaluation fixes the
historical candidate records. The latter two ranking losses are           task type, observation cutoff, and reference emission time, and
computed only when valid positive and negative evidence is                discloses current-event alignment and record-readiness inter-
available.                                                                ventions. Raw-video evaluation additionally includes video de-
   The complete Stage 3 objective is                                      coding, online visual encoding, and runtime prediction. Mech-
                                                                          anism experiments distinguish retrained structural variants
 LStage3 = λgen Lgen + λretain Lretain                                    from inference-time interventions.
                                                                (7)
              + λroute Lroute + λlocal Llocal + λretr Lretr .
                                                                          Baselines and Metrics. Strict comparisons share the test
The three context-selection objectives provide auxiliary super-           split, cutoff, output anchor, input scope, and decoding budget;
vision for memory use. At runtime, the rule-assisted scheduler            results that cannot satisfy this contract are reported as compati-
determines the commentary mode and local context selection,               bility comparisons. We report track-wise BLEU-4, CIDEr [20],
while the query projection learned through Lretr ranks event              and BERTScore-F1 [28]. We compute BERTScore-F1 for all
records. This separates learned context ranking from determin-            methods using RoBERTa-large at layer 17. Memory-to-record
istic runtime decisions.                                                  representation experiments additionally report token-level F1,
                                                                          METEOR, and ROUGE-L. Raw-video efficiency is measured
                                                                          by the 95th-percentile real-time factor (RTF) of the per-minute
5     Experiments                                                         workload.
We evaluate StreamSoccer through common-anchor commen-
tary quality, raw-video efficiency as match history grows,
event-memory representation and context ablations, and a
qualitative case study.


                                                                      5

                                                                         Current-event            Recent-window             Historical-memory
            Method               Frames   Stream   Soccer FT
                                                                CIDEr        B@4         BS   CIDEr    B@4        BS     CIDEr    B@4       BS
                                                          Proprietary MLLMs
           GPT-5.4                 16                            5.93       0.0215   0.8586   14.28    0.0585   0.8784    7.75    0.0405   0.8723
      Qwen3.6-Max-Preview          16                            1.00       0.0092   0.8613    3.23    0.0131   0.8576    3.95    0.0194   0.8655
                                                               Streaming VLMs
   StreamingVLM (ICLR2026)       2 FPS      ✓                   0.7351      0.0018   0.4337   0.0532   0.0015   0.4398   0.0313   0.0000   0.4464
TimeChat-Online (ACM MM2025)     2 FPS      ✓                   1.2771      0.0000   0.4042   0.9740   0.0000   0.4685   1.0078   0.0000   0.4494
 VideoLLM-online (CVPR2024)      2 FPS      ✓                   0.1595      0.0000   0.2345   0.0443   0.0000   0.2008   0.0477   0.0000   0.2393
                                                          Soccer-Specific Models
    UniSoccer (CVPR2025)           30                 ✓          30.97      0.2719   0.6782   27.85    0.0730   0.6510   5.69     0.0317   0.5679
   SoccerMaster (CVPR2026)         30                 ✓          33.35      0.2650   0.6827   23.46    0.0569   0.5984   7.37     0.0273   0.5418
      StreamSoccer (Ours)        2 FPS      ✓         ✓          38.62      0.2929   0.9734   23.96    0.0652   0.9612   17.39    0.0451   0.9636

Table 1: Commentary quality at shared causal output anchors. We report CIDEr, BLEU-4 (B@4), and BERTScore-F1 (BS) for current-event,
recent-window, and historical-memory commentary; higher is better. CIDEr uses the 100× scale. Bold and underlined values denote the best
and second-best result for each metric within each track.


5.2    Commentary Quality
Table 1 compares inference at common reference anchors.
   The proprietary MLLMs receive 16 track-specific sparse
RGB frames per anchor. StreamingVLM, TimeChat-Online,
and VideoLLM-online process the timelines at 2 FPS, with
metrics conditioned on valid outputs. UniSoccer and Soc-
cerMaster are retrained on match-disjoint current-event and
recent-window data and receive 30 causal frames; their his-
torical rows are test-only sparse-history diagnostics with-
out historical-memory training. StreamSoccer uses reference-
anchored replay over 126 half streams, with oracle operational-
event closures, current-event alignment, label-assisted ac-
tion/type metadata, and record-readiness interventions.                     Figure 3: Raw per-minute RTF p95 over 58 source-clean matches
   StreamSoccer obtains the highest reported CIDEr on                       and 174 runs (lower is better). TimeChat-Online stops at its context
current-event and historical-memory commentary and ranks                    limit.
second on recent-window commentary, behind UniSoccer.
B@4 shows the same ordering on current-event and recent-
                                                                            text grows, approaching or exceeding the real-time threshold
window commentary, while StreamSoccer also ranks first on
                                                                            late in the match, whereas TimeChat-Online reaches its con-
the historical-memory track. Recent multi-event aggregation
                                                                            text limit at approximately 55 minutes. These results show that
remains its main relative weakness. The historical rows of the
                                                                            StreamSoccer maintains stable, faster-than-real-time process-
soccer-specific baselines use untrained sparse-frame histories
                                                                            ing as the observed match history grows.
and therefore serve as compatibility comparisons.

5.3 Streaming Efficiency and Long-History                                   5.4 Validating Event Memory as an Intermedi-
    Scaling                                                                     ate Representation
                                                                            To evaluate event memory as an intermediate representation
We further examine whether the computational cost of the
                                                                            for event-record caption generation, we compare recurrent
complete raw-video path grows with the observed match his-
                                                                            event memory with operational-event pooling and fixed-time
tory. Experiments measure the 95th-percentile real-time factor
                                                                            pooling under matched visual inputs and language readout.
(RTF) of the per-minute workload over 174 runs on 58 source-
                                                                            Operational-event pooling shares the same event support as
clean matches. All methods receive the same 2 FPS input; an
                                                                            recurrent memory, providing a matched comparison of re-
RTF below 1 indicates faster-than-real-time processing.
                                                                            current state formation, while fixed-time pooling serves as a
   As shown in Figure 3, StreamSoccer maintains an RTF
                                                                            temporal-window baseline.
p95 of approximately 0.10–0.22 throughout a 90-minute
                                                                               Table 2 shows a consistent ordering across all caption met-
match, without sustained growth as more match history is ob-
                                                                            rics. Recurrent event memory improves Tok-F1 by 0.0533
served. StreamingVLM remains at approximately 0.31–0.47.
                                                                            over fixed-time pooling and by 0.0351 over operational-event
VideoLLM-online becomes increasingly expensive as its con-


                                                                        6

Representation      Tok-F1 B@4 METEOR ROUGE-L CIDEr                         importance of task adaptation. Within the event-memory
                                                                            block, adding the local event-memory buffer improves all
Recurrent memory 0.2642 0.2777        0.2358         0.4335     37.40
Event pooling      0.2290 0.2556      0.2192         0.3986     22.20       three tracks over current memory alone. The full configuration
Fixed-time pooling 0.2108 0.2462      0.2104         0.3916     15.72       further raises the scores to 38.62/23.96/17.39 and performs
                                                                            best on every track, with the largest additional gain on
Table 2: Matched projector-only comparison for memory-to-record             recent-window commentary. Together, the three contexts
consolidation.                                                              support commentary over different temporal ranges.


pooling, with CIDEr gains of 21.68 and 15.21, respectively.
Operational-event pooling also improves Tok-F1 by 0.0182
over fixed-time pooling, showing the benefit of organizing
visual support around operational events rather than a fixed
trailing window. With the event support held fixed, recurrent
event memory provides a further consistent gain, indicating
that recurrent integration of event evolution forms a more
useful intermediate representation for downstream generation.




                                                                            Figure 5: Historical-memory commentary at a common causal an-
Figure 4: Normalized commentary-conditioned temporal relevance
                                                                            chor. The masked future stream is unobserved.
from a frozen offline VLM over a continuous five-minute match
interval. Responses persist across adjacent windows and shift among
action concepts as play evolves.
                                                                            5.5    Qualitative Case Analysis
                                                                            Figure 5 compares historical-memory commentary at a com-
Memory-Scope Analysis. We compare task adaptation and                       mon causal anchor containing both earlier set-piece context
memory scope in two blocks. Direct Qwen3-VL reads causal                    and an ongoing attacking sequence.
30/180/180 s video windows; Qwen3-VL Video-SFT retains                         StreamingVLM produces a repeated goal claim and fails to
this interface and is adapted on the three-track training set.              organize the current play, while TimeChat-Online generates de-
Three separately trained StreamSoccer variants then use cur-                scriptions inconsistent with the match time and score. Stream-
rent event memory only, add the local event-memory buffer, or               Soccer instead connects the ongoing pressure with earlier
further add historical event records. The direct-video and event-           set-piece events and more closely matches the reference. By
memory blocks assess task adaptation and memory scope,                      retaining current, recent, and historical event contexts beyond
respectively.                                                               a finite video window, the layered memory reduces abrupt con-
                                                                            text loss as the window advances and supports more coherent
      Variant                       Current Recent Historical
                                                                            commentary.
      Direct Qwen3-VL                 4.06    2.46       3.08
      Qwen3-VL Video-SFT             27.73   12.98      11.24
                         StreamSoccer variants                              6     Conclusion
      Current memory only              33.03 15.06      13.22
        + Local event-memory buffer 38.57 17.96         17.22               We introduced StreamSoccer, an event-driven system for
        + Historical records (Full)    38.62 23.96      17.39
                                                                            causal streaming soccer commentary. It maintains fixed-budget
                                                                            active event memory, preserves recent completed events, and
Table 3: Track-wise CIDEr for direct-video adaptation and event-
memory scope.
                                                                            consolidates them into retrievable event records to support
                                                                            current-event, recent-window, and historical-memory com-
                                                                            mentary. At common output anchors, StreamSoccer achieves
  Video-SFT raises CIDEr from 4.06/2.46/3.08 to
                                                                            the highest reported CIDEr on the current-event and historical-
27.73/12.98/11.24 across the three tracks, showing the
                                                                            memory tracks, while its raw-video RTF remains below the


                                                                        7

real-time threshold throughout full matches. Memory-scope                          for Coherent Video Paragraph Captioning. In Proceedings of
analysis further shows that recent completed events improve                        the 58th Annual Meeting of the Association for Computational
all three commentary tracks and that the full configuration per-                   Linguistics, 2603–2614.
forms best overall. Together with the representation compari-                 [10] Li, X.; He, Y.; Zu, S.; Li, Z.; Shi, T.; Xie, Y.; and Zhang, K.
son and long-history efficiency results, these findings support                    2025. Multi-Modal Large Language Model with RAG Strate-
event memory as a compact intermediate representation for                          gies in Soccer Commentary Generation. In Proceedings of the
long streaming soccer video.                                                       IEEE/CVF Winter Conference on Applications of Computer
                                                                                   Vision, 6197–6206.

References                                                                    [11] Lin, T.-Y.; Goyal, P.; Girshick, R.; He, K.; and Dollár, P. 2017.
                                                                                   Focal Loss for Dense Object Detection. In Proceedings of
 [1] Bai, S.; Cai, Y.; Chen, R.; Chen, K.; Chen, X.; Cheng, Z.; Deng,              the IEEE International Conference on Computer Vision, 2999–
     L.; Ding, W.; Gao, C.; Ge, C.; Ge, W.; Guo, Z.; Huang, Q.;                    3007.
     Huang, J.; Huang, F.; Hui, B.; Jiang, S.; Li, Z.; Li, M.; Li, M.;
     Li, K.; Lin, Z.; Lin, J.; Liu, X.; Liu, J.; Liu, C.; Liu, Y.; Liu,       [12] Mkhallati, H.; Cioppa, A.; Giancola, S.; Ghanem, B.; and
     D.; Liu, S.; Lu, D.; Luo, R.; Lv, C.; Men, R.; Meng, L.; Ren,                 Van Droogenbroeck, M. 2023. SoccerNet-Caption: Dense
     X.; Ren, X.; Song, S.; Sun, Y.; Tang, J.; Tu, J.; Wan, J.; Wang,              Video Captioning for Soccer Broadcasts Commentaries. In
     P.; Wang, P.; Wang, Q.; Wang, Y.; Xie, T.; Xu, Y.; Xu, H.; Xu,                Proceedings of the IEEE/CVF Conference on Computer Vision
     J.; Yang, Z.; Yang, M.; Yang, J.; Yang, A.; Yu, B.; Zhang, F.;                and Pattern Recognition Workshops, 5074–5085.
     Zhang, H.; Zhang, X.; Zheng, B.; Zhong, H.; Zhou, J.; Zhou,
     F.; Zhou, J.; Zhu, Y.; and Zhu, K. 2025. Qwen3-VL Technical              [13] Qi, J.; Yu, J.; Tu, T.; Gao, K.; Xu, Y.; Guan, X.; Wang, X.; Xu,
     Report. arXiv:2511.21631.                                                     B.; Hou, L.; Li, J.; and Tang, J. 2023. GOAL: A Challeng-
                                                                                   ing Knowledge-Grounded Video Captioning Benchmark for
 [2] Chen, J.; Lv, Z.; Wu, S.; Lin, K. Q.; Song, C.; Gao, D.; Liu, J.-             Real-Time Soccer Commentary Generation. In Proceedings of
     W.; Gao, Z.; Mao, D.; and Shou, M. Z. 2024. VideoLLM-online:                  the 32nd ACM International Conference on Information and
     Online Video Large Language Model for Streaming Video. In                     Knowledge Management, 5391–5395.
     Proceedings of the IEEE/CVF Conference on Computer Vision
     and Pattern Recognition, 18407–18418.                                    [14] Qian, R.; Dong, X.; Zhang, P.; Zang, Y.; Ding, S.; Lin, D.; and
                                                                                   Wang, J. 2024. Streaming Long Video Understanding with
 [3] Deliège, A.; Cioppa, A.; Giancola, S.; Seikavandi, M. J.; Due-                Large Language Models. In Advances in Neural Information
     holm, J. V.; Nasrollahi, K.; Ghanem, B.; Moeslund, T. B.; and                 Processing Systems, volume 37, 119336–119360.
     Van Droogenbroeck, M. 2021. SoccerNet-v2: A Dataset and
     Benchmarks for Holistic Understanding of Broadcast Soccer                [15] Rao, J.; Wu, H.; Jiang, H.; Zhang, Y.; Wang, Y.; and Xie, W.
     Videos. In Proceedings of the IEEE/CVF Conference on Com-                     2025. Towards Universal Soccer Video Understanding. In
     puter Vision and Pattern Recognition Workshops, 4503–4514.                    Proceedings of the IEEE/CVF Conference on Computer Vision
                                                                                   and Pattern Recognition, 8384–8394.
 [4] Giancola, S.; Amine, M.; Dghaily, T.; and Ghanem, B. 2018.
     SoccerNet: A Scalable Dataset for Action Spotting in Soccer              [16] Rao, J.; Wu, H.; Liu, C.; Wang, Y.; and Xie, W. 2024.
     Videos. In Proceedings of the IEEE Conference on Computer                     MatchTime: Towards Automatic Soccer Game Commentary
     Vision and Pattern Recognition Workshops, 1711–1721.                          Generation. In Proceedings of the 2024 Conference on Empiri-
                                                                                   cal Methods in Natural Language Processing, 1671–1685.
 [5] He, B.; Li, H.; Jang, Y. K.; Jia, M.; Cao, X.; Shah, A.; Shrivas-
     tava, A.; and Lim, S.-N. 2024. MA-LMM: Memory-Augmented                  [17] Ridnik, T.; Ben-Baruch, E.; Zamir, N.; Noy, A.; Friedman, I.;
     Large Multimodal Model for Long-Term Video Understand-                        Protter, M.; and Zelnik-Manor, L. 2021. Asymmetric Loss for
     ing. In Proceedings of the IEEE/CVF Conference on Computer                    Multi-Label Classification. In Proceedings of the IEEE/CVF
     Vision and Pattern Recognition, 13504–13514.                                  International Conference on Computer Vision, 82–91.

 [6] Hu, E. J.; Shen, Y.; Wallis, P.; Allen-Zhu, Z.; Li, Y.; Wang, S.;        [18] Song, E.; Chai, W.; Wang, G.; Zhang, Y.; Zhou, H.; Wu, F.;
     Wang, L.; and Chen, W. 2022. LoRA: Low-Rank Adaptation                        Chi, H.; Guo, X.; Ye, T.; Zhang, Y.; Lu, Y.; Hwang, J.-N.; and
     of Large Language Models. In International Conference on                      Wang, G. 2024. MovieChat: From Dense Token to Sparse
     Learning Representations.                                                     Memory for Long Video Understanding. In Proceedings of
                                                                                   the IEEE/CVF Conference on Computer Vision and Pattern
 [7] Jeong, S.; Kim, K.; Baek, J.; and Hwang, S. J. 2025. Vide-                    Recognition, 18221–18232.
     oRAG: Retrieval-Augmented Generation over Video Corpus.
     In Findings of the Association for Computational Linguistics:            [19] Sun, H.; Kertkeidkachorn, N.; and Shirai, K. 2026. Visual
     ACL 2025, 21278–21298.                                                        and Memory-Augmented Soccer Commentary Generation. In
                                                                                   Proceedings of the 64th Annual Meeting of the Association for
 [8] Jin, Z.; Qin, X.; Zhou, S.; Yun, K.; and Jia, J. 2026. Towards                Computational Linguistics, 10614–10629.
     Automatic Soccer Commentary Generation with Knowledge-
     Enhanced Visual Reasoning. Accepted at IEEE International                [20] Vedantam, R.; Zitnick, C. L.; and Parikh, D. 2015. CIDEr:
     Conference on Multimedia and Expo, arXiv:2604.00057.                          Consensus-Based Image Description Evaluation. In Proceed-
                                                                                   ings of the IEEE Conference on Computer Vision and Pattern
 [9] Lei, J.; Wang, L.; Shen, Y.; Yu, D.; Berg, T.; and Bansal, M.                 Recognition, 4566–4575.
     2020. MART: Memory-Augmented Recurrent Transformer


                                                                          8

[21] Wang, H.; Feng, B.; Lai, Z.; Xu, M.; Li, S.; Ge, W.; Dehghan,
     A.; Cao, M.; and Huang, P. 2025. StreamBridge: Turning Your
     Offline Video Large Language Model into a Proactive Stream-
     ing Assistant. In Advances in Neural Information Processing
     Systems, volume 38, 132332–132359.

[22] Xu, R.; Xiao, G.; Chen, Y.; He, L.; Lu, Y.; and Han, S. 2026.
     StreamingVLM: Real-Time Understanding for Infinite Video
     Streams. International Conference on Learning Representations,
     arXiv:2510.09608.

[23] Yan, Y.; Xu, J.; Di, S.; Liu, Y.; Shi, Y.; Chen, Q.; Li, Z.; Huang,
     Y.; and Xie, W. 2025. Learning Streaming Video Representa-
     tion via Multitask Training. In Proceedings of the IEEE/CVF
     International Conference on Computer Vision, 9900–9912.

[24] Yang, H.; Rao, J.; Wu, H.; and Xie, W. 2026. SoccerMaster:
     A Vision Foundation Model for Soccer Understanding. In
     Proceedings of the IEEE/CVF Conference on Computer Vision
     and Pattern Recognition, 21549–21560.

[25] Yao, L.; Li, Y.; Wei, Y.; Li, L.; Ren, S.; Liu, Y.; Ouyang, K.;
     Wang, L.; Li, S.; Li, S.; Kong, L.; Liu, Q.; Zhang, Y.; and Sun,
     X. 2025. TimeChat-Online: 80% Visual Tokens Are Naturally
     Redundant in Streaming Videos. In Proceedings of the 33rd
     ACM International Conference on Multimedia, 10807–10816.

[26] You, L.; Huang, W.; Xie, X.; Wei, X.; Li, B.; Lin, S.; Li, Y.;
     and Wang, C. 2025. TimeSoccer: An End-to-End Multimodal
     Large Language Model for Soccer Commentary Generation.
     In Proceedings of the 33rd ACM International Conference on
     Multimedia, 3418–3427.

[27] Zhang, H.; Wang, Y.; Tang, Y.; Liu, Y.; Feng, J.; and Jin, X.
     2025. Flash-VStream: Efficient Real-Time Understanding for
     Long Video Streams. In Proceedings of the IEEE/CVF Interna-
     tional Conference on Computer Vision, 21059–21069.

[28] Zhang, T.; Kishore, V.; Wu, F.; Weinberger, K. Q.; and Artzi, Y.
     2020. BERTScore: Evaluating Text Generation with BERT. In
     International Conference on Learning Representations.




                                                                           9

A     Evidence and Evaluation Contract                                   representation comparison in Appendix D uses 10,000 paired
                                                                         match-cluster bootstrap replicates.
The paper uses separate protocols for controlled commentary
quality, streaming state execution, and raw-video efficiency.
Keeping these protocols separate prevents a controlled output-
                                                                         A.4    Metrics and Interpretation Boundaries
anchor experiment from being interpreted as an evaluation of             Table A.4 groups the reported metrics by the question they
autonomous speaking decisions.                                           answer. Text-reference similarity, retrieval, continuous exe-
                                                                         cution, and raw-video efficiency are evaluated separately; a
A.1    Claim–Evidence Map                                                strong value in one group does not substitute for evidence in
                                                                         another.
Table A.1 records what each headline experiment supports
and, equally importantly, what it does not test.

A.2    Evaluation Protocol Matrix
We distinguish four evaluation settings in Table A.2. Sample-
level conditional evaluation reads a preconstructed causal sam-
ple and is used for model-development diagnostics. Reference-
anchored streaming replay advances persistent state over each
half but takes the output anchor and task from the test row.
Free-scheduler streaming replay advances the same type of
state while allowing the deterministic rule-assisted scheduler
to choose a commentary mode or silence. Raw-video scal-
ing includes video decoding and online visual encoding and
measures system cost as the visible history grows.
   The frozen reference-anchored run behind the StreamSoc-
cer row of Table 1 uses checkpoint step 1,000. It processes
86,145 causal clips from 63 test matches (126 half streams),
emits all 3,789 test anchors, and constructs 20,689 event-
record traces. Inference uses cached Qwen tokens, oracle oper-
ational closures, rule memory gating, embedding-based top-3
retrieval, same-half eligibility, and a 90-s minimum histori-
cal gap. Current-event identity alignment and record-readiness
intervention are evaluation controls. The result establishes con-
trolled streaming quality, not free-scheduler system quality.

A.3    Baseline and Statistical Contract
The external rows in the main table have different native inter-
faces. Table A.3 makes the consequential differences explicit.
We call a comparison strict only when the test split, causal
cutoff, output anchor, input scope, and decoding budget can
be aligned. A row that preserves the method’s native interface
but cannot meet all of these conditions is a compatibility com-
parison; it is retained for context and does not constitute a
controlled architectural ranking.
   CIDEr is reported on the 100× scale. BERTScore-F1 uses
the shared RoBERTa-large scorer at layer 17, and all generated-
output rows are rescored by the same evaluation code. Uncer-
tainty is clustered by match because anchors from the same
match are not independent. For a paired comparison we re-
sample matches with replacement and retain all anchors be-
longing to the sampled matches. When only one training seed
is available, the resulting confidence interval quantifies test-
set variation, not training variance; we report the checkpoint
and seed rather than implying multi-seed stability. The frozen




                                                                    10

  Paper claim                            Primary evidence                              Supported interpretation                      Outside the experiment’s scope
  Commentary quality             at      Reference-anchored streaming re-              Conditional generation quality at
                                                                                                    Free speaking-time selection,
  shared causal anchors                  play and common-anchor base-                  fixed legal output anchors for the
                                                                                                    naturally available event records,
                                         lines                                         three commentary tracks
                                                                                                    or a purely visual front end
  Availability-aware semantic            Frozen four-way blinded LLM au-               Reference-conditioned judge pref-
                                                                                                    Human preference, claim-level
  preference at shared anchors           dit against silver references                 erence over the fixed 3,789-anchor
                                                                                                    factuality, historical-record attri-
                                                                                       population, including missing-
                                                                                                    bution, free speaking-time selec-
                                                                                       output penalties
                                                                                                    tion, or judge-model generaliza-
                                                                                                    tion
  Event memory is a useful in- Matched        recurrent-memory, Downstream event-record caption Natural event discovery, full
  termediate representation    operational-event-pooling, and decodability under a matched lan- record factuality, or equal up-
                               fixed-time-pooling comparison    guage readout and adaptation bud- stream training cost
                                                                get
  Accessible memory scope Separately trained memory-scope Observed differences between con- Statistical significance of every
  changes track-specific com- variants in the main text         figurations with different accessi- incremental gain or a causal de-
  mentary quality                                               ble memory scopes and training composition of every component
                                                                targets
  Long-history processing re- Raw-video per-minute RTF scal- Growth of end-to-end processing Scheduler quality or the response
  mains efficient              ing over full matches            workload as more match history is latency of an individual commen-
                                                                observed                            tary utterance

Table A.1: Claim–evidence map for the headline results. Each row deliberately limits the interpretation to the corresponding evaluation
protocol.




 Setting            Visual input and state      Output time / task   Event closure       Action/type metadata Current-event         Record readiness       Main use
                                                                                                              alignment
 Sample-level con- Preconstructed          or Given by sample     Controlled or mate- Controlled fields       Given by sample Preconstructed evi- Conditional gener-
 ditional           cached sample; no                             rialized                                    IDs               dence context          ation and matched
                    full-half replay required                                                                                                          ablations
 Reference-         Continuous        cached Reference anchor Oracle operational Label-assisted           ac- Just-completed    Historical anchors de- Main-paper
 anchored replay    Qwen tokens at 2 FPS; and task type           closures             tion/type fields       event aligned to terministically drain common-anchor
                    state persists within                                                                     the current-event pending caption jobs commentary qual-
                    each half                                                                                 target            before retrieval       ity
 Free-scheduler re- Continuous        cached Rule-assisted sched- Predicted    transi- Current audited re- None from refer- Natural asynchronous Cadence,           mode
 play               Qwen tokens; state uler                       tion plus duration play is label-assisted ence targets        readiness              counts,      delay,
                    persists within each                          rollover                                                                             duplicates,     and
                    half                                                                                                                               readiness audit
 Raw-video scaling Raw video decoding, Fixed evaluation Predicted              transi- Predicted front-end None from refer- Runtime-managed            Per-minute RTF,
                    online visual encoding, workload; separate tion plus duration metadata                    ence targets      records                VRAM, coverage,
                    persistent state          from native free rollover                                                                                and history scaling
                                              scheduling


Table A.2: Evaluation protocol matrix. Table 1 uses the reference-anchored row. It evaluates commentary quality under controlled anchors; it
does not evaluate the speaking scheduler or natural record readiness.




    Method family                       Input     Stream state Soccer FT Anchor/interface                     Coverage treatment                   Contract
    Proprietary MLLMs                 16 frames        No            No     Track-specific causal sparse     One request per test anchor; invalid Compatibility
                                                                            frames at each anchor            calls must be reported
    General streaming VLMs             2 FPS           Yes           No     Continuous causal timeline with  Metrics are conditioned on valid out- Compatibility
                                                                            anchored scoring                 puts; context-limit and invalid-output
                                                                                                             coverage are disclosed separately
    Soccer-specific models            30 frames        No            Yes    Causal sparse frames at each an- Retrained current/recent rows use the Current/recent stricter;
                                                                            chor                             match-disjoint split; historical rows historical compatibility
                                                                                                             are test-only sparse-history diagnos-
                                                                                                             tics
    StreamSoccer                       2 FPS           Yes           Yes    Reference-anchored continuous 3,789/3,789 anchors emitted; inter- Controlled reference re-
                                                                            replay                           ventions disclosed in Table A.2        play


       Table A.3: Protocol cards for the method families in the main commentary-quality table. FT denotes task-specific fine-tuning.




                                                                                      11

    Metric                  Definition                                                         Interpretation boundary
    Token F1                Harmonic mean of token-level precision and recall against the      Direct lexical-content overlap; insensitive to unsupported facts expressed with
                            reference                                                          overlapping words
    BLEU-4                  Modified 1- to 4-gram precision with a brevity penalty             Local phrase agreement; brittle to valid paraphrases and not a factuality metric
    METEOR                  Unigram alignment combining precision, recall, and an order-       More recall-sensitive than BLEU, but still reference-dependent
                            ing penalty
    ROUGE-L                 Longest-common-subsequence overlap between prediction and          Sequence-level content coverage and ordering, not historical-evidence use
                            reference
    CIDEr                   TF–IDF-weighted n-gram agreement; displayed on the 100×            Main caption-style content score; scales and scorer versions must not be
                            scale                                                              mixed
    BERTScore-F1            Contextual-token similarity under the shared RoBERTa-large         Semantic reference similarity; does not establish factual correctness
                            layer-17 scorer
    Valid coverage          Non-empty valid outputs divided by requested output anchors        Must accompany quality scores so failed requests are not silently removed
    Strict blind win rate   Fraction of the fixed test population for which an anonymized      Availability-aware preference against one silver reference under one judge,
                            candidate is selected under the fixed judge configuration;         not human-verified semantic correctness
                            NO_RESPONSE cannot win
    R@k / MRR               Fraction of eligible positives in the top k, and mean reciprocal   Retrieval ranking on the declared eligible population; does not show that
                            positive rank                                                      generation used the record
    Retrieval-ready rate    Decisions at which at least one eligible, fully inserted event     Runtime record availability; distinct from retrieval correctness
                            record is available
    RTF                     Processing wall time divided by represented video duration    Values below one are faster than real time; cached-replay and raw-video RTFs
                                                                                          are not interchangeable
    Latency / VRAM          Request p50/p95 wall time and peak process memory             Tail response and resource cost under the stated timing boundary and valid-
                                                                                          run population
    Clustered 95% CI        Bootstrap interval obtained by resampling matches and retain- Test-population variation; with one training seed it is not training-seed uncer-
                            ing their anchors                                             tainty


Table A.4: Metric definitions and permitted interpretations. No automatic reference-similarity metric is treated as a direct factuality measure.




                                                                                   12

B Data Construction and Operational-                                               Data level                                Count
  Event Semantics                                                                  SoccerNet matches / half streams     500 / 1,000
                                                                                   Non-overlapping 4-s clips               685,903
B.1    Sources, Funnel, and Match-Disjoint Splits                                  Rule-derived operational events         166,419
                                                                                   MatchTime matches used                       422
We use SoccerNet full-match videos and action timestamps [3,                       Caption-aligned operational events       15,189
4] to construct the causal video stream and operational events.                    Current-event samples                    15,189
MatchTime commentary [16] provides the text used for the                           Recent-window samples                      7,127
three-track commentary data. SoccerNet-Caption [12] supplies                       Historical-memory samples                  5,323
the legacy memory-to-record representation benchmark used                          Total three-track samples                27,639
in Appendix D. The roles and frozen data funnel are shown in
Table B.1.                                                             Table B.1: Frozen data funnel. Commentary alignment covers a
                                                                       salient subset of all operational events rather than a uniform sample
   The 422 MatchTime matches are split at match level using
                                                                       of match states.
the sorted match ID: 70% train, 15% validation, and 15% test.
Table B.2 shows the resulting counts. The canonical audit finds
no match or sample-ID overlap across splits. Every sample                  Split          Matches Current Recent Historical         Total
                                                                           Train                295   10,853   5,013      3,775 19,641
                                                                           Validation            64    2,286   1,105        818 4,209
                                                                           Test                  63    2,050   1,009        730 3,789
                                                                           Total                422   15,189   7,127      5,323 27,639

                                                                                     Table B.2: Match-disjoint three-track split.


                                                                       stores a causal cutoff and provenance event IDs; automated
                                                                       checks reject video, local-event, or historical references that
                                                                       form after that cutoff.

                                                                       B.2     Operational Eventization and Boundary
                                                                               Timeline
                                                                       Each half is partitioned into non-overlapping four-second clips.
                                                                       For data assignment, clip Ct uses the half-open interval [st , et ),
                                                                       so an action timestamp a belongs to Ct iff st ≤ a < et . The
                                                                       causal model may use Ct only after et ≤ τt . At 2 FPS, a full
                                                                       clip contains eight sampled frames.
                                                                          Operational eventization groups the SoccerNet action times-
                                                                       tamps using deterministic football rules. Set pieces and ad-
                                                                       ministrative actions can start a new event. Finish, stoppage,
                                                                       administrative, and eligible clearance actions can close the
                                                                       active event after the triggering clip has been included. A
                                                                       maximum duration Dmax = 24 s closes an overly long state,
                                                                       and the last active state is deterministically closed at half end.
                                                                       These are operational units for memory control; they are not
                                                                       manually segmented natural events.
                                                                          Table B.3 gives the exact action groups used by the eventizer.
                                                                       When a clip contains several actions, a fixed priority resolves
                                                                       the primary action: goals and shots precede penalties and
                                                                       cards, followed by fouls/offside, set pieces, clearance and ball-
                                                                       out actions, substitutions, kick-off, and end-of-period control
                                                                       labels. A card that coincides with a stoppage is retained in the
                                                                       stoppage episode rather than forcing a redundant start.
                                                                          Here, R EQUESTS N EW E VENT covers set pieces and admin-
                                                                       istration/discipline actions except a card coincident with an
                                                                       active stoppage, while H AS T ERMINAL ACTION covers finish,
                                                                       stoppage, administration/discipline, and clearance without an
                                                                       immediate set-piece, finish, or stoppage follow-up. Annotated


                                                                  13

   Group                       SoccerNet actions                                              Operational role
   Set piece               Corner, Throw-in, Direct free-kick, Indirect free-kick, Penalty, Closes an existing state before Ct and starts
                           Kick-off                                                         a new event at Ct
   Finish                  Goal, Shots on target, Shots off target                          Included in the active event, then closes it as
                                                                                            terminal_finish
   Stoppage                Ball out of play, Foul, Offside                                  Included in the active event, then closes it as
                                                                                            terminal_stoppage
   Defensive resolution    Clearance                                                        Closes after Ct only when the next clip con-
                                                                                            tains no set piece, finish, or stoppage follow-
                                                                                            up
   Administration / disci- Substitution, Yellow card, Red card, Yellow-to-red card, End Starts a new event unless a card coincides
   pline                   of period                                                        with an active stoppage; closes after inclu-
                                                                                            sion
   Open play               No action from the groups above                                  Continues the active state; its type is up-
                                                                                            graded when the first meaningful action ar-
                                                                                            rives

Table B.3: Deterministic action groups and their operational-event effects. These rules organize memory lifecycles; they do not define natural
event ground truth.


next-clip actions are used only to construct offline episode              match and half. A caption is eligible when its timestamp lies
labels and are not model inputs. A start-triggered clip belongs           inside the event interval or no more than 15 s outside it. A
to the new event; a terminal-action clip remains in the event             second action-anchored path admits a caption up to 30 s from a
that it closes.                                                           compatible event action, accommodating delayed goal or shot
   The implementation places the transition label on the first            commentary while still requiring semantic action agreement.
clip of the new event. Figure B.1 shows the ownership con-                Candidates are ranked deterministically by text validity, action
vention as a flow. At a reset, the previous state is exported             compatibility, importance, absence of multi-event ambiguity,
before the arriving clip initializes the next event. A terminal-          availability and distance of an action anchor, membership in
action clip remains in the event it closes, and current-event             or distance to the event window, annotation-label availability,
supervision observes only the completed state.                            and finally caption ID. Semantically anchored high-confidence
   The transition head predicts bt , the operational-transition           candidates are assigned first across a match. In the frozen
indicator. Training supplies a binary operational-transition              dataset, a caption ID is consumed after assignment, so one
label and masks duration-rollover positions from that loss. ρt            caption supervises at most one canonical event. Event IDs,
is the deterministic duration safeguard, and the final reset is           action sets, timestamps, match state, and split membership are
rt = bt ∨ ρt (with deterministic stream-end closure handled               fixed before any language rewriting.
separately). Thus transition, rollover, and final reset are not              Automated quality control checks causal validity,
interchangeable labels.                                                   match/half consistency, event-ID existence, one-to-one
   The frozen eventizer produces 166,419 operational events               current-caption assignment, duplicate sample IDs, and split
with mean duration 16.49 s and median duration 20 s. A total              isolation. Text transformations preserve deterministic team,
of 66,941 events (40.2%) close by the maximum-duration safe-              time, action, and score fields outside unconstrained language
guard. The large rollover fraction is why our claims are con-             generation. The frozen automatic audit establishes structural
sistently phrased in terms of rule-derived operational events,            consistency and traceability; it does not constitute human
not natural semantic-boundary annotations.                                verification of every generated or rewritten sentence.

B.3     Three-Track Supervision and Quality Con-                          C     Reproducible Implementation
        trol
MatchTime commentary descriptions are aligned to opera-                   C.1    Architecture Specification
tional events using match, half, temporal proximity, and action           The pretrained backbone is Qwen3-VL-8B-Instruct [1]. The vi-
compatibility, and each description is assigned to at most one            sual encoder and base language-model weights are frozen. Ta-
event. The aligned description and deterministic time, action,            ble C.1 lists the fixed dimensions of the reported configuration.
event-type, and match-state fields form a data-side reference             The Clip Event Adapter produces Km = 9 clip-level event
record. This record is used to construct supervision; at runtime,         tokens (one special token and eight slots). The active mem-
historical records are generated from completed event memory              ory uses the same token budget, and the memory-to-language
instead.                                                                  projector produces Kp = 8 soft prefix tokens.
   Candidate generation first restricts captions to the same                 The transition head compares the previous active state with


                                                                     14

Algorithm B.1 Rule-derived operational eventization for one half
Require: temporally ordered clips C1 , . . . , CT , assigned action timestamps, maximum duration Dmax
Ensure: ordered operational-event episodes
 1: active ← ∅
 2: for each clip Ct in temporal order do
 3:     actions ← A SSIGNEDACTIONS(Ct )
 4:     next_actions ← A SSIGNEDACTIONS(Ct+1 ) if t < T , else ∅
 5:     if active = ∅ then
 6:         active ← S TART E VENT(Ct )
 7:     else if R EQUESTS N EW E VENT(Ct , actions) then
 8:         C LOSE E VENT(active)
 9:         active ← S TART E VENT(Ct )
10:     end if
11:     ATTACH(active, Ct , actions)
12:     U PDATE E VENT T YPE(active, actions)
13:     if H AS T ERMINAL ACTION(Ct , actions, next_actions) then
14:         C LOSE E VENT(active)
15:         active ← ∅
16:     else if D URATION(active) ≥ Dmax then
17:         C LOSE E VENT(active, max_duration)
18:         active ← ∅
19:     end if
20: end for
21: if active ̸= ∅ then
22:     C LOSE E VENT(active, half_end)
23: end if


                                                                   Closure and post-event path
                         Event j clips                                                    Completed memory                     Post-event
                                                       Close and export
                        Ct−2 , Ct−1             =⇒                              =⇒          Mjc enters Bt           =⇒        current-event
                                                       the previous state
                    terminal clip stays here                                                                                  commentary

                                                                            Next-event path
                     New-event trigger, or              Arriving Ct belongs                   Initialize the next                Continue with
                                                =⇒                                  =⇒                                   =⇒
                  clip after terminal closure              to event j + 1                      active memory                        Ct+1

              At a reset, export precedes initialization. Duration rollover uses the same reset path but is not an operational-transition positive.

Figure B.1: Boundary and clip-ownership convention. The data eventizer stores the transition label on the first clip of the new event. At reset,
the pre-reset state is the completed memory and the current clip initializes the next state.


the current clip and receives action and age cues. On reset,
the pre-reset state is exported as Mjc . Completed event mem-
ories enter Bt immediately, while record caption generation
and deterministic record assembly complete asynchronously
before Rj becomes eligible for Lt . Historical records are text
supplied to the language prompt; they are not additional latent
memory tokens.

C.2     Three-Stage Training
Table C.2 summarizes the configured training recipes. The pre-
trained backbone tensors are loaded in bfloat16, and bfloat16
is enabled only on supported trainer paths. The frozen artifacts
do not establish automatic mixed-precision execution for every
trainer.




                                                                                 15

   Track                          Construction contract
   Current-event                  Context: just-completed Mjc and causal match state. Target: one post-event commentary sentence. Provenance: current
                                  event ID, cutoff, and alignment metadata.
   Recent-window                  Context: active context and completed local events from the preceding 180 s. Target: one recent multi-event summary.
                                  Provenance: selected local event IDs and cutoff.
   Historical-memory              Context: current/local context plus eligible earlier same-match, same-half records. Target: one sentence relating current
                                  play to earlier context. Provenance: historical source IDs, candidate set, and cutoff.

Table B.4: Construction contract for the three commentary tracks. Every conditioning item must exist no later than the stored causal cutoff.




Figure B.2: Causal commentary-data construction. Action timestamps and deterministic rules define operational-event intervals; MatchTime
supplies the main three-track branch and SoccerNet-Caption the Stage 2 supervision branch. Candidate pools and split assignments are fixed
before model-assisted rewriting, while selected evidence IDs are validated before the final match-disjoint manifests.


    Component / symbol                               Reported value                          Specification
    Backbone                                         Qwen3-VL-8B-Instruct                    Frozen visual encoder and frozen base LLM
    Visual/LLM hidden size dv , dl                   4096 / 4096                             Pretrained token spaces
    Event-memory hidden size dm                      1024                                    Adapter, active memory, and completed event memory
    Clip Event Adapter A                             2 layers, 8 heads                       Cross-attention resampler; Km = 9 output tokens
    Memory update U                                  2 layers, 8 heads                       Memory-to-clip attention, self-attention, FFN, and per-
                                                                                             token gate Gt
    Memory initializer I                             1 layer                                 Initializes a new active state from Et
    Memory-to-language projector Pθ                  2 layers, 8 heads                       Kp = 8 projected soft-prefix tokens
    Maximum active duration Dmax                     24 s                                    Deterministic duration-rollover safeguard
    LoRA for Stages 2–3                              r = 8, α = 16, dropout 0.05             Targets q_proj, k_proj, v_proj, and o_proj

                                         Table C.1: Architecture specification for the paper-facing configuration.

  Stage                 Trainable path                           Per-process batch / accumu- Learning rate and schedule     Main objective / budget
                                                                 lation

  1: streaming event Clip Event Adapter, event-memory encoder, 1 / 16                       10−4 ;     500-step warmup; Teacher-forced reset; up to 50k steps;
  memory             transition and auxiliary event heads                                   AdamW                        weights 0.5 clip action, 1.0 transition,
                                                                                                                         1.0 completed-event action set, 0.3 event
                                                                                                                         type
  2: memory-to-record   Memory projector and language LoRA; base 1 / 16                     Projector 10−4 , LoRA 10−5 ; Assistant caption tokens only; projector
                        LLM frozen                                                          500-step warmup              alignment then LoRA warmup and joint
                                                                                                                         fitting; target length 192
                                                                                                         −5
  3: multi-context com- Language LoRA, memory projector, 2 / 8 per process                  LoRA 2×10 , projector 3× Three-track response CE with auxil-
                                                                                              −5
  mentary               route/local/retrieval auxiliary heads; Stage-1                      10 ; 500-step warmup         iary context losses; 10k configured
                        memory cached/frozen in the reported run                                                         budget; prompt/target/generation limits
                                                                                                                         2048/128/96


Table C.2: Three-stage training configuration. The displayed batch size is per process. Stage 3 uses prompt profile paper_clean_v2 and
seed 42 for the configured sampler.


                                                                               16

   The memory-cache Stage 3 training path requires an explicit            Runtime parameter                         Value
Stage 1 checkpoint matching the materialized memory tokens                Clip duration / sampling                  4 s / 2 FPS
and stores that frozen Stage 1 state in the Stage 3 checkpoint.           Local event-memory buffer horizon / maxi- 180 s / 4 events
The local step-1,000 replay artifact does not retain the training         mum selected
                                                                          Historical retrieval                      embedding top-3
launch command or source-checkpoint hashes, so it does not                Historical eligibility                    same half, gap ≥ 90 s
independently verify Stage 2 checkpoint initialization for this           Current-event cooldown                    12 s
run. Stage 3 uses a memory-cache curriculum: the first 5,000              Recent-window tick / minimum events       120 s / 3
configured steps use task-legal teacher-forced context, while             Window cooldown after event output        20 s
                                                                          Historical cooldown / minimum records     180 s / 8
the next 5,000 expose runtime-selected context, increasing                Historical score threshold                0.12
the predicted-context ratio from 0.10 to 0.50 every 250 steps.            Scheduler priority                        history > event > recent
The main-text quality result uses checkpoint step 1,000 and is            Commentary decoding                       deterministic, max 96 tokens
evaluated by reference-anchored replay. This checkpoint lies              Record-caption decoding                   deterministic, max 64 tokens
in the teacher-forced phase and has not undergone the second-
phase runtime-context exposure. The frozen replay protocol               Table C.3: Default runtime and rule-assisted scheduler settings. The
                                                                         replay in Table 1 fixes output anchors and therefore does not evaluate
records the config, checkpoint, reference, and clip SHA-256
                                                                         these scheduler thresholds.
hashes together with the effective inference settings.

C.3 Inference, Retrieval, and Scheduler Param-                           memory is immediately available, whereas an event record
    eters                                                                becomes historically retrievable only after caption generation,
                                                                         deterministic assembly, and insertion complete. The reference-
Table C.3 separates memory/retrieval settings from the rule-             anchored protocol deterministically drains pending jobs before
assisted speaking policy. The scheduler is deterministic and             retrieval at a historical anchor; the free-scheduler protocol does
is included to reproduce executed system behavior; it is not             not. On the frozen main-table replay, eight parallel workers
a learned policy and is not ranked as a separate scientific              process 86,145 clips and insert 20,689 ready records. These
contribution.                                                            workers partition independent half streams; state is not shared
   Event closures enqueue caption jobs. The completed event              across halves.

                                                                         Caption-queue and record-readiness timeline. At closure,
                                                                         the pre-reset state is exported as Mjc , inserted immediately
                                                                         into Bt , and enqueued as a caption job. It is not yet part of the
                                                                         event-record LTM Lt . A drain projects the completed memory,
                                                                         generates the event-record caption cj , attaches deterministic
                                                                         identity, time, action, type, and match-state fields, and inserts
                                                                         the resulting auditable record Rj when its generated caption
                                                                         is non-empty. Only a non-empty record whose insertion has
                                                                         completed is retrieval-eligible, so

                                                                                    Mjc ∈ Bt =⇒ caption job =⇒ cj ready,
                                                                                      cj ready =⇒ Rj ∈ Lt .

                                                                         The cached-token replay batches at most four caption jobs.
                                                                         With its zero timer-wait setting, normal draining occurs when
                                                                         a batch fills, before a pending record would age out of the
                                                                         local event-memory buffer, or at stream end. A historical ref-
                                                                         erence anchor additionally forces pending jobs to drain, which
                                                                         is the record-readiness intervention disclosed in Table A.2.
                                                                         Free-scheduler replay never drains because of a target anchor
                                                                         and therefore observes natural asynchronous readiness. The
                                                                         frozen raw-video deployment runtime interprets zero wait as
                                                                         immediate draining; its timing is reported separately from
                                                                         cached replay.

                                                                         C.4     Artifact Provenance
                                                                         Table C.4 provides stable labels for the results used in Appen-
                                                                         dices A–D. These labels identify result-specific frozen sources



                                                                    17

 ID            Result                  Step / seed   Population                         Representation        Tok-F1 B@4 METEOR ROUGE-L CIDEr
 ANCHOR-S1K Main-paper StreamSoccer 1,000 / 42       63 matches; 3,789 an-              Recurrent memory      0.2642 0.2777    0.2358     0.4335   37.40
            commentary-quality row                   chors                              Event pooling         0.2290 0.2556    0.2192     0.3986   22.20
 REP-MEM    Recurrent event memory 3,000 / 42        49 matches; 1,726                  Fixed-time pooling    0.2108 0.2462    0.2104     0.3916   15.72
            representation row                       events
 REP-EVENT  Operational-event pooling 3,000 / 42     49 matches; 1,726
            row                                      events                       Table D.1: Matched memory-to-record representation comparison
 REP-FIXED  Fixed-time pooling row    3,000 / 42     49 matches; 1,726            on 1,726 events from 49 matches. CIDEr uses the 100× scale.
                                                     events

                                                                                          Tok-F1 difference                   Mean      95% paired CI
Table C.4: Stable artifact labels for the protocol and representation
results in Appendices A–D.                                                                Memory − event pooling        0.0351 [0.0259, 0.0444]
                                                                                          Memory − fixed pooling        0.0533 [0.0448, 0.0625]
                                                                                          Event pooling − fixed pooling 0.0182 [0.0114, 0.0252]
without exposing server absolute paths, usernames, or machine
names.                                                                            Table D.2: Tok-F1 differences from 10,000 paired match-cluster
                                                                                  bootstrap replicates.
    Result-specific protocol and evaluation files, rather than this
PDF, store the available content hashes, commands, check-
point identities, and scorer settings. The frozen local records                   test set. The stored decoder drops some leading special-token
do not contain a unified release manifest or a code revision                      fragments. A deterministic text-only sensitivity repair yields
hash, so this appendix does not claim either. The three rep-                      Tok-F1 values of 0.3093, 0.2705, and 0.2566 for recurrent
resentation rows share the same implementation, data order,                       memory, event pooling, and fixed-time pooling, respectively,
targets, projector initialization, optimization budget, and de-                   and preserves the three-method ordering. Table D.1 reports
terministic decoding settings; only the representation and its                    the unrepaired frozen decoder outputs and supports matched-
fitted checkpoint differ.                                                         budget representation decodability only; it does not establish
                                                                                  never-observed-test generalization, record factuality, or multi-
                                                                                  seed training stability.
D Event-Memory Mechanism Evi-
  dence
                                                                                  E Commentary Quality,                                        Memory
D.1 Matched Intermediate-Representation                                             Scope, and Retrieval
    Comparison
We directly compare three visual summaries for event-record                       E.1     Expanded Commentary-Quality Results
caption generation. Recurrent event memory exports Mjc when                       Table E.1 adds metrics and coverage for the StreamSoccer
an operational event closes. Operational-event pooling av-                        row in the main commentary-quality table. These values come
erages clip-level event tokens over the same event support,                       from the same step-1,000 reference-anchored replay described
isolating the value of recurrent state formation. Fixed-time                      in Appendix A; they do not constitute a separate free-scheduler
pooling averages at most six clips from the trailing 24 s, pro-                   evaluation. The replay emits one valid output at every one of
viding a simple temporal-window control. Every row supplies                       the 3,789 test anchors, with no empty generations.
a 9 × 1024 representation to an independently fitted but archi-                      Retrieval traces provide a separate diagnostic of historical-
tecturally identical projector and language readout initialized                   record availability. Among 324 frozen retrieval-loss queries
from the same state.                                                              with positive supervision, embedding retrieval obtains R@1 =
   All three methods are trained for 3,000 optimizer steps                        0.0741, R@3 = R@5 = 0.1327, and MRR = 0.1003. In total,
with global batch 16, giving 48,000 sampled-event exposures                       371 anchored outputs contain retrieved records, and 43.92%
per row. Inference is deterministic with a 64-token genera-                       of scheduler decisions are retrieval-ready under this controlled
tion limit. Recurrent memory exceeds operational-event pool-                      replay. These figures characterize the frozen retriever and do
ing by 0.0351 Tok-F1 and fixed-time pooling by 0.0533; the                        not establish that every retrieved record improves the generated
paired intervals exclude zero. Operational-event pooling also                     commentary.
exceeds fixed-time pooling by 0.0182 Tok-F1, with 95% in-
terval [0.0114, 0.0252]. The event-pooling–versus–fixed-time
contrast supports event-aligned temporal support, whereas
                                                                                  E.2     Blinded LLM Semantic Audit
the recurrent-memory–versus–event-pooling contrast supports                       We conduct a fixed-protocol four-way blinded audit over
learned state formation under matched event support.                              all 3,789 test anchors from 63 matches. For each anchor,
   This experiment is deliberately bounded. It uses one seed                      a temperature-zero GPT-5.6-terra judge receives the silver
and the legacy 5,676-train/1,726-test protocol. The final check-                  reference, task description, and four candidate slots under a
points are compared at a fixed step rather than selected in-                      sample-specific deterministic permutation. Model identities
dependently. The 1,726-event population is a legacy devel-                        are withheld from the prompt. A missing model output re-
opment/evaluation population rather than a never-observed                         mains in its randomized slot as NO_RESPONSE and cannot


                                                                             18

                    Track                   N    Valid Tok-F1      B@4 METEOR ROUGE-L CIDEr                     BS
                    Current-event     2,050 100%        0.3234 0.2929          0.2487       0.4606   38.62 0.9734
                    Recent-window     1,009 100%        0.3499 0.0652          0.1518       0.2680   23.96 0.9612
                    Historical-memory   730 100%        0.2292 0.0451          0.1441       0.2146   17.39 0.9636

Table E.1: Additional StreamSoccer commentary metrics under reference-anchored replay. CIDEr uses the 100× scale, BS denotes BERTScore-
F1, and valid coverage is the fraction of requested anchors producing a non-empty output.


win; every strict win rate therefore uses the full 3,789-anchor         model uses a relevant record. We therefore perform a con-
population rather than a valid-output-only subset. All four             trolled intervention on historical-positive anchors while hold-
models respond on 1,086 anchors, and at least one external              ing the checkpoint, current and local context, output anchor,
model has NO_RESPONSE on the remaining 2,703 anchors.                   and decoding settings fixed. The three non-empty arms each
Response rate is reported beside preference so availability is          use three records, whereas the no-record arm removes the
visible alongside preference.                                           historical block.
   The judge selects StreamSoccer on 3,530 of 3,789 an-                     Table E.4 reports the completed same-checkpoint interven-
chors, giving a strict win rate of 93.16% with match-clustered          tion on a frozen set of 209 historical-memory anchors from 56
95% CI [92.32%, 94.01%]. This ordering holds on each com-               matches (79 half streams). Current/local latent context, output
mentary track. The randomized label positions A–D receive               anchor, decoding, and the non-historical prompt are identical
960, 971, 911, and 947 wins, respectively (25.34%, 25.63%,              across arms; only the textual historical-record block changes.
24.04%, and 24.99% of judged anchors), so the result is not             Every requested output is non-empty. The runtime-ranked arm
concentrated in one displayed position. Under the declared              bypasses the learned NULL decision solely to impose the
NO_RESPONSE-cannot-win protocol, StreamSoccer is the                    same three-record input budget as the other non-empty arms;
preferred available response against the silver reference across        it is therefore a controlled retrieval diagnostic rather than the
the fixed test population. This single-judge audit does not con-        native online policy.
vert silver references into human preference labels or establish            Injecting matched hard-negative records instead of no his-
claim-level factual correctness. It ranks final outputs and does        torical record raises per-anchor token-F1 by 0.1298 (match-
not determine whether a retrieved historical record supports            clustered 95% CI [0.1157, 0.1441]). Oracle-ID injection raises
or causes a historical-memory response.                                 it by 0.1393 over no historical record (95% CI [0.1253,
                                                                        0.1538]). The paired intervals for runtime minus matched
E.3    Memory-Scope Analysis                                            hard negatives (∆ = −0.0042; 95% CI [-0.0222, 0.0137])
                                                                        and oracle minus runtime (∆ = +0.0137; 95% CI [-0.0043,
The main text compares separately trained configurations with           0.0318]) both include zero. Among the three non-empty arms
progressively broader accessible context. Table E.3 reports the         with a fixed top-3 budget, the audit detects no automatic-metric
locally verified CIDEr values alongside the protocol details            advantage of runtime-ranked records over hard negatives and
in this appendix. These rows are configuration comparisons:             no automatic-metric gap to the oracle arm. The no-record con-
changing memory scope also changes the context and ob-                  trasts show that adding a historical-record block changes the
jectives available during training, so the differences are not          generator’s automatic overlap, but neither comparison estab-
inference-only causal ablations of one checkpoint.                      lishes semantic use of relevant historical evidence or superior
   Each frozen evaluation summary contains 3,789 exact-ID               runtime retrieval.
matches and no unmatched outputs. The current-only and lo-
cal event-memory buffer rows use their respective step-10,000
retrained checkpoints; the full row uses the selected step-1,000
full-model checkpoint. Relative to the current-only configu-
ration, the local event-memory buffer configuration is higher
by 5.54, 2.89, and 4.00 CIDEr on the current, recent, and
historical tracks. Relative to the local event-memory buffer
configuration, the full configuration is higher by 0.05, 6.01,
and 0.17 CIDEr, respectively. These are configuration-level
differences and do not isolate the causal effect of retrieved
historical records on a particular generation.

E.4    Historical-Record Intervention
The retrieval diagnostics above measure whether the expected
source is found, but they do not isolate whether the language



                                                                   19

                                         Method            Current Recent Historical        Overall [95% CI] Response
                                         StreamSoccer       90.73   96.63         95.21 93.16 [92.32, 94.01]    100.00
                                         StreamingVLM        8.68    3.37          4.38     6.44 [5.65, 7.21]    93.77
                                         TimeChat-Online     0.59    0.00          0.41     0.40 [0.21, 0.61]    41.20
                                         VideoLLM-online     0.00    0.00          0.00     0.00 [0.00, 0.00]    64.61


Table E.2: Strict win rate and response rate (%) in the frozen blinded LLM semantic audit. Current, recent, and historical contain 2,050,
1,009, and 730 anchors. Overall intervals use 10,000 match-cluster bootstrap replicates over 63 matches; missing outputs remain in the fixed
denominator and cannot win.


    Configuration                       Current Recent Historical                  the local event-memory buffer immediately, but a historical
                                                                                   record becomes eligible only after captioning, assembly, and
    Current memory only                  33.03     15.06       13.22
                                                                                   insertion.
    + local event-memory buffer          38.57     17.96       17.22
                                                                                      To quantify the reference-triggered readiness intervention,
    Full three-scope model               38.62     23.96       17.39
                                                                                   we audit the 730 historical-memory anchors against an oth-
                                                                                   erwise identical natural-queue shadow that disables anchor-
Table E.3: Verified CIDEr (100×) results for the separately trained
memory-scope configurations.                                                       triggered draining. Table F.3 reports the paired result. Ref-
                                                                                   erence anchors trigger pending caption consolidation at 594
                                                                                   anchors and drain 1,269 caption jobs. Every force-drained
Historical input              Records    Tok-F1    B@4     CIDEr       BS
                                                                                   job corresponds to an event ending 4–76 s before its anchor,
No historical record               0     0.1426   0.0169    2.61    0.8543         below the frozen 90-s historical eligibility gap. Consequently,
Matched hard-negative top-3        3     0.2724   0.0726   30.92    0.8922
Runtime-ranked top-3†              3     0.2682   0.0697   30.15    0.8906
                                                                                   reference-induced consolidation changes neither the eligible
Oracle-ID top-3‡                   3     0.2819   0.0841   37.96    0.8947         candidate set nor retrieved record identities, and it makes no
                                                                                   positive historical evidence newly available at any audited
Table E.4: Automatic overlap diagnostics for the four-arm historical-              anchor.
record intervention. All arms use the identical 209-anchor population
and have 100% valid coverage. CIDEr uses the 100× scale and BS
                                                                                   F.3      Free-Scheduler Execution Audit
denotes BERTScore-F1. † The learned NULL decision is bypassed
only to fix the three-record budget. ‡ The positive record is placed at            We additionally audit a frozen free-scheduler replay to demon-
rank 1; this is a controlled oracle, not native online performance.                strate that the state, caption queue, retrieval, and rule-assisted
                                                                                   speaking path execute over complete half streams. This run
                                                                                   uses checkpoint step 7,000, cached Qwen tokens, predicted
F      Continuous Execution and Long-                                              operational transitions, embedding retrieval with same-half
       History Efficiency                                                          and 90-s-gap eligibility, and label-assisted action/type fields.
                                                                                   It is an execution audit rather than a ranking of scheduler
F.1     Raw-Video Efficiency                                                       strategies.
                                                                                      Only 88 of 5,949 free-scheduler outputs occur within one
The raw-video benchmark includes video decoding, online                            second of a reference anchor. Text metrics on that small
visual encoding, persistent state updates, and the fixed evalu-                    matched subset would therefore confound coverage and timing
ation workload. It is separate from the native free-scheduler                      with language quality and are not used as commentary quality
policy. Table F.1 reports p95 cumulative real-time factor (RTF)                    evidence.
and the p95 peak VRAM at the last supported horizon.
   StreamSoccer’s source-clean cohort contains 58 matches
and 174 complete runs. The full-match RTF has median 0.1163                        G Auditable Cases and Failure Analy-
and p95 0.1221; a match-cluster bootstrap gives a median-
RTF interval of [0.1137, 0.1183]. Whole-run peak VRAM has                            sis
median 17,992 MiB and p95 17,996 MiB.
                                                                                   G.1       Case-Selection Protocol
F.2 Record Readiness and Latency Breakdown                                         The gallery uses only frozen test outputs. For each of the three
                                                                                   commentary tracks, we retain the five pre-indexed candidates
Table F.2 decomposes the measured StreamSoccer work-                               in the frozen case manifest; row i aligns candidate i from the
load into auditable wall-time components. The entries are                          current-event, recent-window, and historical-memory tracks.
component-wise p95 RTFs computed over the full run; be-                            This fixed five-by-three ordering is recorded with the sam-
cause their tails need not occur on the same request, their sum                    ple IDs in the frozen selection manifest and is not changed
is not an isolated commentary latency.                                             after rendering. Each card shows causal visual evidence, the
   Request-level end-to-end p95 latency is 2.467, 3.826, 3.855,                    reference, three external streaming VLM outputs, and the
and 3.801 s at T15, T30, T45, and T90, respectively. Record-                       StreamSoccer output. The displayed text is a literal, compact
caption work is asynchronous: completed event memory enters


                                                                             20

                                           Method              T15      T30     T45     T90    Peak VRAM
                                           StreamingVLM       0.274   0.285    0.291   0.285   17,072 MiB
                                           TimeChat-Online*   0.138   0.231    0.322       –   77,603 MiB
                                           VideoLLM-online    0.171   0.259    0.328   0.559   50,969 MiB
                                           StreamSoccer       0.110   0.119    0.119   0.122   17,996 MiB


Table F.1: Raw-video efficiency. T15–T90 are p95 cumulative RTFs after 15, 30, 45, and 90 minutes of observed match time. Peak VRAM is
the p95 value at the last valid horizon. * TimeChat-Online has no T90 value because its supported context ends before that horizon.


                Component                  p95 RTF                              Audit item                                                        Value

                Raw video decode             0.0053                             Half streams / clips                                      126 / 86,145
                                                                                Commentary outputs                                                5,949
                Visual encoding              0.0273
                                                                                Comments per minute                                             1.0505
                State update                 0.0040                             Current / recent / historical                      2,976 / 2,820 / 153
                External generation wall     0.0201                             Caption jobs                                                    20,658
                Native generation wall       0.0692                             Ready / empty captions                                       20,654 / 4
                                                                                Exact / near-duplicate rate                               0.000168 / 0
Table F.2: Diagnostic component-wise p95 RTFs for the frozen raw-               Event-to-comment delay                                             4.0 s
                                                                                Total latency p50 / p95                                 2.357 / 4.209 s
video StreamSoccer workload. Prompt construction, post-processing,              Scheduler steps with retrieval-ready records 82,770 / 86,145 (96.08%)
and residual overhead are not separately tabulated.
                                                                              Table F.4: Continuous free-scheduler execution audit. The scheduler
      Audit item                                          Value               is rule-assisted and the run retains label-assisted action/type metadata.
      Historical-memory anchors                         730
      Anchors with pending jobs (forced / shadow) 594 / 603
      Reference-triggered drain batches                 594
      Unique force-drained caption jobs              1,269
      Eligible candidate set changed                0 / 730
      Retrieved record identities changed           0 / 730
      Positive-evidence readiness changed           0 / 730

Table F.3: Paired record-readiness audit of the 730 historical-memory
anchors. The forced condition reproduces reference-anchored replay;
the natural-queue shadow disables only anchor-triggered caption
draining.


prefix of the frozen output; the full output and exact color-span
audit remain in the associated case-card artifact.

G.2     Success and Failure Gallery
Figure G.1 lays out five aligned rows of examples. Columns
correspond to current-event, recent-window, and historical-
memory commentary, respectively; each card retains only vi-
sual evidence frames, with no timestamps or timeline. Light
blue-grey identifies the reference, amber identifies external
streaming VLMs, and blue identifies StreamSoccer. Red text
marks wording heuristically flagged as unsupported, repetitive,
malformed, or generic; green text marks StreamSoccer word-
ing heuristically aligned to the reference event/evidence. These
colors are qualitative reading aids rather than population-level
error rates.




                                                                        21

               Current-event commentary                                                                 Recent-window commentary                                                    Historical-memory commentary



   Reference (GT)                                                                           Reference (GT)                                                                 Reference (GT)
   [PLAYER] ([TEAM]) is caught offside!                                                     [TEAM_HOME] have built sustained set-piece                                     [TEAM_AWAY] keep the pressure on, following
                                                                                            pressure, winning back-to-back corners after a shot                            earlier corners with another close-range chance that
   StreamingVLM
                                                                                            on target, with the ball repeatedly...                                         goes wide.
   He's got a good record against Fulham. 10 goals.
                                                                                            StreamingVLM                                                                   StreamingVLM
   11 appearances. 10 goals. 11 appearances.
                                                                                            have to head it back to the goalkeeper.                                        He scored five goals. That's a pretty good return.
   TimeChat-Online
                                                                                                                                                                           Yeah, I mean, he's a quality player.
                                                                                            TimeChat-Online
   The match between FC Barcelona and RC Celta
                                                                                                                                                                           TimeChat-Online
   de Vigo is underway, with the scoreboard                                                 The match between FC Barcelona and Málaga
   showing...                                                                               CF is tied at 0-0, with the game clock...                                      The match between RCD Espanyol and Real
                                                                                                                                                                           Madrid is played on a green field with white...
   VideoLLM-Online                                                                          VideoLLM-Online
                                                                                                                                                                           VideoLLM-Online
   You were in the stadium, you were in the                                                 You're watching a football match. You're
   stadium, you were in the stadium, you...                                                 watching the match. You're in the stadium.                                     You, You, The, and, You, The, and, You, The,
                                                                                                                                                                           and, The, and, You, The, and, and,...
   StreamSoccer                                                                             StreamSoccer
                                                                                                                                                                           StreamSoccer
   [PLAYER] ([TEAM]) is caught offside .                                                    After a lively spell with a corner and a shot on
                                                                                            target , play has swung end to end,...                                         [TEAM_AWAY] come forward once more,
                                                                                                                                                                           building on the pressure they showed earlier with
                                                                                                                                                                           a couple of corners and...

               Current-event commentary                                                                 Recent-window commentary                                                    Historical-memory commentary



   Reference (GT)                                                                           Reference (GT)                                                                 Reference (GT)
   [PLAYER] ([TEAM]) is awarded a yellow card.                                              After a brief stoppage for a minor knock, play                                 [TEAM_AWAY] are back over a dead ball,
                                                                                            resumes at a steady tempo with one side pushing...                             echoing that earlier indirect free-kick spell they
   StreamingVLM
                                                                                                                                                                           produced.
                                                                                            StreamingVLM
   think it's a corner. Yeah, I think it's a corner as
                                                                                                                                                                           StreamingVLM
   well.                                                                                    He's got to be careful. He's got to be careful.
                                                                                            He's got to be careful.                                                        score. It's a great ball in from Pique. It's a great
   TimeChat-Online
                                                                                                                                                                           run from Suarez.
                                                                                            TimeChat-Online
   The match between Málaga CF and FC
                                                                                                                                                                           TimeChat-Online
   Barcelona is underway, with the scoreboard                                               'Las Palmas 0 - 0 Barcelona'
   showing 0-0 at...                                                                                                                                                       The match between Real Madrid and FC
                                                                                            VideoLLM-Online
                                                                                                                                                                           Barcelona is a thrilling encounter, with both
   VideoLLM-Online
                                                                                            You, You, The, ] Assistant, You, The, ] Assistant,                             teams showcasing...
   ,,,] , ] ,, ] , ] , ] , ] , ] , ] ,...                                                   You, The, The, You, ] Assistant, You,...
                                                                                                                                                                           VideoLLM-Online
   StreamSoccer                                                                             StreamSoccer
                                                                                                                                                                           The,] ,] ,] ,] ,] ,] ,] ,] ,] ,] ,] ,] ,] ,] ,] ,]...
   [PLAYER] ([TEAM]) is shown a yellow card .                                               After a brief stoppage for a foul, play has stayed
                                                                                                                                                                           StreamSoccer
                                                                                            lively with one side building down the flank...
                                                                                                                                                                           [TEAM_AWAY] threaten once more from a
                                                                                                                                                                           dead-ball situation, having already tested
                                                                                                                                                                           [TEAM_HOME] with earlier free-kick and
                                                                                                                                                                           throw-in deliveries.

                                            Current-event commentary                                            Recent-window commentary                              Historical-memory commentary



                                 Reference (GT)                                                       Reference (GT)                                            Reference (GT)
                                 [PLAYER] ([TEAM]) takes the corner but fails to                      After a spell of pressure around the box and a            [TEAM_AWAY] keep the pressure on, following
                                 find any of his teammates.                                           throw-in deep on the flank, play turns scrappy...         that earlier half-chance and the strike off the post
                                                                                                                                                                with another effort...
                                 StreamingVLM                                                         StreamingVLM
                                                                                                                                                                StreamingVLM
                                 He's got a chance to score here. He's got a                          They've got a good shape. Good balance. Good
                                 chance to score here.                                                energy. And they're moving the ball well.                 box. Here's James Rodriguez, who's been given a
                                                                                                                                                                new contract by Real Madrid.
                                 TimeChat-Online                                                      TimeChat-Online
                                                                                                                                                                TimeChat-Online
                                 The match between Real Madrid and RCD                                The match between SEV and RMA is tied at 0-0,
                                 Espanyol is in progress, with the score tied at...                   with the clock showing 12:00.                             The match between Getafe and Real Madrid is
                                                                                                                                                                set to begin, with the scoreboard showing 0-0...
                                 VideoLLM-Online                                                      VideoLLM-Online
                                                                                                                                                                VideoLLM-Online
                                 You, You,,,,, You,,,, You,                                                          You were in the stadium, you were in the
                                 and,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,,, stadium, you were in the stadium, you...   ] , You, ] , ] ,] ,] ,] , You, ] ,] ,] , You,...
                                 StreamSoccer                                                         StreamSoccer                                              StreamSoccer
                                 [PLAYER] ([TEAM]) takes the corner but fails to                      After a brief spell of pressure around the box, play      [TEAM_AWAY] are asking more questions now,
                                 find any of his teammates .                                          has been broken up by a foul and...                       with another effort after earlier set-piece pressure
                                                                                                                                                                and a goal from a. ..



Figure G.1: Five qualitative rows, each containing one frozen case from the current-event, recent-window, and historical-memory commentary
tracks. The three column labels define the task type; no event timestamps or timelines are shown. Full frozen outputs, sample IDs, and coloring
reasons are retained in the accompanying case-card audit. Rows 1–3 are shown here and the figure continues on the following pages.




                                                                                                                                    22

        Current-event commentary                                 Recent-window commentary                                Historical-memory commentary



Reference (GT)                                           Reference (GT)                                           Reference (GT)
[PLAYER] ([TEAM]) tries to play a long through           After a foul and restart, [TEAM_HOME] worked             [TEAM_AWAY] are threatening again from dead
ball into [PLAYER], but the defence breaks the           the right flank into a throw-in near the box, but        balls, with this free-kick chance following earlier
move down.                                               the...                                                   set-piece pressure.
StreamingVLM                                             StreamingVLM                                             StreamingVLM
Here's a chance for Getafe. It's a good ball in.         performance against Valencia, and he's been              He's been caught short once or twice.
It's a good opportunity for Getafe.                      very good for Real Madrid.
                                                                                                                  TimeChat-Online
TimeChat-Online                                          TimeChat-Online
                                                                                                                  The match between Real Madrid and RC
The match between Real Madrid and CD                     The match between Real Sociedad and Real                 Deportivo La Coruña is played on a green field...
Leganés is in progress, with the score tied at...        Madrid is in progress, with the score tied at...
                                                                                                                  VideoLLM-Online
VideoLLM-Online                                          VideoLLM-Online
                                                                                                                  , The, The,, The, The, The, The, The, The, The,,,
I'm happy to help you with that! Here's a                You, You,] Assistant,] Assistant, You, You, The,]        The, The, The, The, The,, The,...
possible response: "Hey, what's this?                    Assistant, You, The, You, The, Assistant,]
                                                                                                                  StreamSoccer
                                                         Assistant, You, The,...
StreamSoccer
                                                                                                                  [TEAM] are back over a dead ball here, with this
                                                         StreamSoccer
[PLAYER] ([TEAM]) tries to find one of his                                                                        corner following earlier ones in the half.
teammates with a through ball, but the move is           After a brief midfield spell, play has been broken
stopped...                                               up by a throw-in and a foul near the...

        Current-event commentary                                 Recent-window commentary                                Historical-memory commentary



Reference (GT)                                           Reference (GT)                                           Reference (GT)
[PLAYER] ([TEAM]) brings his opponent down.              [TEAM_HOME] build sustained pressure down the            [TEAM_HOME] are building another set-piece
                                                         right and from the edge of the box, ending with a        spell, having also worked an earlier short corner.
StreamingVLM
                                                         fierce...
                                                                                                                  StreamingVLM
Here's Asensio. He's been given a new lease of
                                                         StreamingVLM
life. He's been given a new contract.                                                                             it's a goal! It's a goal! It's a goal! It's a goal! It's
                                                         He's got 11 goals for them already this season.          a goal!
TimeChat-Online
                                                         TimeChat-Online                                          TimeChat-Online
'LaLiga' appears on the screen, indicating the
ongoing match is part of the LaLiga competition.         The match between Real Betis and Real Madrid             The match between Villarreal and Real Madrid
                                                         is in progress, with the score tied at...                is set to begin, with the scoreboard showing
VideoLLM-Online
                                                                                                                  Villarreal...
                                                         VideoLLM-Online
The, The, The, The, The, The, The, The, The,
                                                                                                                  VideoLLM-Online
The, The, The, The, The, The, The,...                    The, The, The, The,,,, The, The, The,,,, The,
                                                         The,,,, The, The,,,, The, The,, The,,, The, The,,,,...   A,] ,] ,] ,] ,] ,] ,] ,] ,] ,] ,] ,] ,] ,] ,] ,]...
StreamSoccer
                                                         StreamSoccer                                             StreamSoccer
[PLAYER] ([TEAM]) is penalised for a foul .
                                                         After a spell of pressure down the right and a shot      [TEAM] keep the pressure on, forcing another set
                                                         from the edge of the box that...                         piece after earlier free-kick and corner situations
                                                                                                                  in this half.


                                                    Figure G.1: Qualitative gallery, continued (rows 4–5).




                                                                                  23

G.3    Mechanically Audited Failures                                    Artifact ID         Paper-facing role and frozen evidence records

This subsection reports deterministic mechanical failures only.         ANCHOR-S1K          Reference-anchored StreamSoccer quality and re-
                                                                                            trieval diagnostics. Records: protocol and content
The fixed-protocol four-way audit in Appendix E.2 ranks                                     hashes; command; traces; predictions; evaluation sum-
the four permuted candidate slots, including NO_RESPONSE,                                   mary
and does not assign claim-level semantic-error labels; no               REP-MEM             Recurrent event-memory representation result.
population-level semantic-error frequency is reported. In the                               Records: checkpoint hash; predictions; scores; paired
                                                                                            bootstrap
step-10,000 reference-anchored replay, 4 of 3,789 commentary            REP-EVENT           Operational-event pooling result. Records: checkpoint
outputs contain CJK or mojibake characters, including one                                   hash; predictions; scores; paired bootstrap
output containing both repetition and encoding contamination.           REP-FIXED           Fixed-time pooling result. Records: checkpoint hash;
The same audit flags 38 of 20,689 generated caption records.                                predictions; scores; paired bootstrap
                                                                        SCOPE-CUR           Current-memory-only configuration. Records: replay
In the step-7,000 free-scheduler replay, 4 of 20,658 record                                 command and evaluation summary
captions are empty; the commentary exact-duplicate rate is              SCOPE-LOCAL         Current plus local event-memory buffer configuration.
0.000168 and the near-duplicate rate is zero.                                               Records: replay command and evaluation summary
                                                                        SCOPE-FULL          Full three-scope configuration. Records: replay com-
                                                                                            mand and evaluation summary
H Scope, Limitations, and Artifact In-
                                                                       Table H.1: Reproduction map for the frozen results and audits. Each
  dex                                                                  stable ID names the evidence records supporting the corresponding
                                                                       paper-facing result.
H.1    Scope and Limitations
                                                                        Artifact ID         Paper-facing role and frozen evidence records
The following boundaries apply to the evidence in the main
text and this appendix.                                                 RAW-EWL             Raw-video efficiency, coverage, and stage timing.
                                                                                            Records: run manifest; per-request timings; aggre-
                                                                                            gate tables
   • Operational events are deterministic, rule-derived units           FREE-S7K            Free-scheduler continuous-execution audit. Records:
     for state control, not unconstrained discovery of natu-                                traces; queue audit; outputs; summary
     ral semantic events. The 24-s rollover safeguard closes            HIST-CF209          Four-arm historical-record intervention. Records: pro-
     40.2% of constructed events.                                                           tocol; 209-anchor manifest; 836 outputs; evaluation
                                                                                            summary; match-cluster bootstrap
                                                                        READY-730           Paired record-readiness audit. Records: protocol; 730
   • MatchTime alignment covers 9.13% (15,189 / 166,419)                                    paired rows; drain traces; audit summary
     of all operational events and therefore emphasizes mo-             BLIND-3789          Four-way blinded LLM semantic audit. Records: pro-
     ments for which commentary supervision is available.                                   tocol and source hashes; 3,789 permuted ballots; de-
                                                                                            coded judgments; match-cluster bootstrap
   • The main commentary table is reference-anchored and                FAIL-S10K           Step-10,000 reference-anchored mechanical failure
     uses oracle operational closure, current-event align-                                  audit. Records: commentary and record outputs; char-
                                                                                            acter, repetition, and encoding audit; aggregate counts
     ment, label-assisted action/type metadata, and a record-           CASE-FROZEN         Fixed qualitative gallery. Records: selection manifest;
     readiness intervention.                                                                displayed records; exact outputs; highlight/render au-
                                                                                            dit
   • The free-scheduler audit uses checkpoint step 7,000,
     cached visual tokens, and label-assisted action/type meta-                       Table H.1: Reproduction map, continued.
     data. It demonstrates continuous execution, not a purely
     visual, target-independent commentary benchmark.
                                                                             prompt rather than human preference or claim-level fac-
   • The raw-video benchmark uses a fixed current-                           tuality.
     event/recent-window/historical-memory request work-
     load to compare history scaling; it does not evaluate each           • Experiments use one soccer data ecosystem. Cross-
     method’s native speaking decisions.                                    league, cross-language, and broadcast-style generaliza-
                                                                            tion have not been established.
   • The deployed scheduler is deterministic and rule-assisted.
     Scheduler strategy learning is outside the paper’s central           • Retained context-token count is not instrumented in the
     claim.                                                                 current raw-video artifact. Zero-valued context fields in
                                                                            diagnostic logs must not be interpreted as proof that no
   • Generated event-record captions are model outputs rather               context was retained.
     than verified facts. Record availability is evaluated sep-
     arately from downstream commentary quality, and no
     record-level factual-correctness claim is made.
                                                                       H.2      Reproduction Map
                                                                       Table H.1 extends the stable labels in Table C.4 to every frozen
   • The blinded semantic audit uses one temperature-zero              result and audit reported in this appendix.
     LLM judge and silver references. It measures availability-           The map uses stable IDs instead of absolute machine paths.
     aware, reference-conditioned preference under the frozen          Each result is backed by a frozen run-specific protocol or


                                                                  24

manifest together with the listed row-level outputs or traces           LLM Usage
and aggregate summary. Large row-level files are not dupli-
cated in this PDF. The historical intervention, record-readiness        ChatGPT was used to aid in polishing the writing, including
audit, blinded semantic audit, and case-gallery selection are           grammar, readability, and sentence clarity. Separately, GPT-
complete.                                                               5.6-terra was used as the single evaluator in the blinded se-
                                                                        mantic audit in Appendix E.2. It ranked anonymized candidate
                                                                        commentaries against a silver reference under a frozen prompt;
                                                                        its judgments were used only for evaluation and were not used
                                                                        as training targets.




                                                                   25
