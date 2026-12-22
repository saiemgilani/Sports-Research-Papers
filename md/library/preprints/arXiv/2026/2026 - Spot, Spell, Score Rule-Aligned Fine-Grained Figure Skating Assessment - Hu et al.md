<!-- source: library/preprints/arXiv/2026/2026 - Spot, Spell, Score Rule-Aligned Fine-Grained Figure Skating Assessment - Hu et al.pdf -->
<!-- item: https://arxiv.org/abs/2612.26562 -->
<!-- authors: Han Hu, Dongheng Lin, Jianbo Jiao -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-22; equations, tables and figures are NOT preserved - consult the PDF for those -->

# Spot, Spell, Score: Rule-Aligned Fine-Grained Figure Skating Assessment

                                                Spot, Spell, Score: Rule-Aligned Fine-Grained Figure Skating Assessment

                                                                                      Han Hu, Dongheng Lin, Jianbo Jiao
                                                                    The MIx Group, School of Computer Science, University of Birmingham, UK
                                                                            {hxh347, dxl594}@student.bham.ac.uk, j.jiao@bham.ac.uk




                                                                     Abstract                                 each element occurred, what it was, or how well it was per-
arXiv:2612.26562v1 [cs.CV] 16 Dec 2026




                                                                                                              formed. How close can a machine come to scoring a program
                                           Automatic figure skating assessment is dominated by end-
                                           to-end regression, where a model watches an entire program
                                                                                                              the way officials do, rather than merely predicting its final
                                           and predicts its final score in a single step. Official judging    score? This paper is our attempt at an answer.
                                           works differently: the technical element score (TES) is assem-         The element name does more than describe what hap-
                                           bled element by element, the exact identity of each element        pened: it determines the BV used to calculate TES. To see
                                           determines a base value fixed by the rulebook, and only exe-       how much this matters, we take the ground-truth element
                                           cution quality is left to judgment. Direct regression therefore    names from FineFS (Ji et al. 2023), look up their BVs, and
                                           entangles a value that should be looked up with a quality that     add them without using GOE or video features. These BV-
                                           should be assessed. We present a rule-aligned framework that
                                                                                                              only totals have a Spearman correlation of 0.93 with the
                                           restores this structure: it spots each element, spells its exact
                                           name among 205 rule-defined categories, retrieves the corre-       official TES. A related result was reported on Fis-V, where
                                           sponding base value from the official table rather than predict-   BV lookup from supplied element names reached a correla-
                                           ing it, and scores execution separately. Naming each element       tion of 0.76 (Rai and Kovashka 2025). Why can BV lookup
                                           exactly poses two challenges, one temporal and one structural:     alone track TES so closely? The answer lies in how TES is
                                           the decisive evidence, such as a single rotation, can be briefer   constructed. Official scoring follows a chain: find each el-
                                           than the temporal resolution of program-level features, and        ement, name it exactly, retrieve its BV from the rulebook,
                                           the 205 names form a long-tailed vocabulary whose members          judge how well it was performed, and assemble the TES. Ex-
                                           share components and ordinal relations. We address them with       act naming is the link between what happened on the ice and
                                           Temporal Foveation, which re-examines localised jumps and          the value that enters the score. These element-level decisions
                                           spins at sub-second density, and the Atom Patch, which injects
                                                                                                              do not simply explain a final score after it has been produced.
                                           compositional and ordinal structure into name prototypes. A
                                           separate audio-visual branch with an explicit rhythm represen-     They are the units from which TES is built, allowing each
                                           tation predicts the program component score (PCS). On the          element’s contribution to be inspected separately. Figure 1
                                           figure skating benchmark FineFS, our method achieves state-        places this scoring protocol beside our system.
                                           of-the-art performance on all TES metrics and most PCS met-            Computer vision has mostly entered the task from the
                                           rics, and produces an auditable score sheet of segments, exact     far end of this chain. Most action quality assessment (AQA)
                                           names, base values, and execution grades. The project page is      models treat several minutes of skating as one long signal and
                                           at: https://happy-new-bears.github.io/spot-spell-score/.           predict the final score directly (Xu et al. 2019; Xu, Zeng, and
                                                                                                              Zheng 2022; Xia et al. 2023; Xu et al. 2025). Recent figure-
                                                                 Introduction                                 skating models also use element-level information, but that
                                         When a figure skater lands a jump, the first response is not a       information enters as supplied names, localisation cues, or
                                         number but a name: the technical panel calls it, for instance,       coarse categories predicted alongside the score (Ji et al. 2023;
                                         a triple Axel. Under the scoring system of the International         Rai and Kovashka 2025; Wang, Wang, and Zhao 2025). The
                                         Skating Union (ISU), each called element has a base value            rulebook has already done part of the scoring. Every exact
                                         (BV) listed in the official Scale of Values, while judges sepa-      element name maps to a BV fixed for the season. Once the
                                         rately assess its grade of execution (GOE): each judge grades        name is known, the correct BV comes from a single table
                                         the execution on a scale from −5 to +5, and the averaged             lookup. Yet direct TES regression folds this rule-fixed value
                                         grade is converted into GOE points in proportion to the BV.          and execution quality into the same prediction. So what is
                                         The BV and GOE are combined element by element to form               missing is not a better regressor. It is the middle link between
                                         the technical element score (TES). Most automatic scoring            the video and the rulebook. Our system brings this missing
                                         models proceed differently: they watch the complete program          link back into the task and makes it necessary for the score.
                                         and predict its score directly. They do not need to say when         It finds each element, predicts its exact name, uses that name
                                                                                                              to retrieve the corresponding BV from the official table, and
                                         Copyright © 2027, Association for the Advancement of Artificial      assesses execution separately. The TES is not predicted in
                                         Intelligence (www.aaai.org). All rights reserved.                    one leap. It is built element by element, and every link can
  0:00                                                                                                                                                  2:53

                          jump                   jump       spin                    spin              jump          sequence            sequence




                                                  input video           spot it               spell it              score it         final score
              takeoff    3 turns   landing

                                                                                  BV official table                                          protocol
                                                    Triple Axel !
                                                                                                                               ...
                                                                                                               +1     +2

                                                                                    1A       1.10
         Official
                                                                                                                                     3A 8.00 +1.6 9.6

                                                                                                                                     CCoSp4
                                                                                    2A       3.30
         Scoring                                                                                               GOE +1.6              StSq3
                                                                                    3A       8.00
                                                         3A                                                                               sum = TES
                          spot each element                                   lookup: fixed by rule          human judgment


                                                    205 element names
                                                                                  BV official table                                           Ours
                                                                                    1A       1.10                                    3A 8.00 +1.6 9.6

          Ours                                             3A                       2A       3.30
                                                                                                                               GOE   CCoSp4

      Spot-Spell-Score                                                                                                               StSq3
                                                                                    3A       8.00
                         temporal localisation                                                                                            sum = TES
                                                                              lookup: fixed by rule
                                                 retrieve element name                                       learn from videos


Figure 1: Our Spot–Spell–Score pipeline mirrors the judging protocol used to compute TES: find each element, name it exactly,
look up its BV in the official table, and grade execution.


be evaluated on its own.                                                   with their broader localisation context. The Atom Patch
   The missing link sounds simple: recover each element’s                  restores structure to element-name representations through
exact name from the video. In practice, two problems stand in              shared parts and the rule-defined order of rotation counts and
the way, and existing approaches leave both unresolved. The                technical levels. Evidence learned from common names can
first difficulty is time. Some elements last half a minute. Oth-           therefore support related rare names. Once the exact name
ers are over in a second. A step sequence keeps going long                 is known, the corresponding BV comes from the official ta-
enough for a model to watch it unfold. A jump leaves the ice,              ble. This value is looked up, not predicted. GOE is assessed
turns three or four times, and lands before that second is up,             separately. TES then follows from the two according to the
and a single rotation, in a jump or a spin, passes in a fraction           rulebook’s own arithmetic. The three stages produce measur-
of it. Yet program-level representations commonly describe                 able intermediate outputs: a segment, an exact name, and a
both at one feature per second. That rate is sufficient for a              GOE. The program component score (PCS) is handled sepa-
sequence but too coarse for jumps and spins. The sequence                  rately by an audio-visual branch that models how the skating
remains visible across many features, whereas a rotation that              relates to the music and represents rhythm explicitly.
changes the exact name of a jump or spin may occur within                     Our contributions are summarised as follows:
a single feature. The second difficulty is structure. FineFS
                                                                            • We formulate fine-grained figure skating assessment as a
contains more than 200 exact element names, and their fre-
                                                                              rule-aligned Spot–Spell–Score chain that uses each exact
quencies form a long tail. Other figure-skating datasets are
                                                                              name to retrieve its BV from the official table rather than
annotated at a comparable scale (Liu et al. 2023; Ding et al.
                                                                              predicting it. Its three links remain separately measurable:
2024). Yet the names are related rather than independent. A
                                                                              localisation, exact naming, and execution grading.
quadruple jump may be rare, but the same jump type often
appears as a double or triple. The complete name may be                     • We propose Temporal Foveation, which restores sub-
rare, but its parts recur across many other names. A useful                   second detail in time, and the Atom Patch, which restores
representation should keep these relationships visible. A flat                structure to element-name representations through shared
label space is blind to all of this. It does not show which                   parts and the rule-defined order of rotation counts and
names share a jump type or differ by one rotation. The long                   technical levels.
tail gives a rare name few examples of its own. A flat label
space provides no explicit way to support it with evidence                  • We introduce a separate audio-visual branch that repre-
from related common names.                                                    sents rhythm explicitly for PCS prediction.
   Our model follows the official scoring chain. It spots each              • The proposed approach obtains the best results on ev-
element, spells its exact name, and scores how well it was                    ery TES metric and on most PCS metrics on the FineFS
done. Temporal Foveation restores detail in time through                      benchmark. We further report exact-name prediction ac-
dense sub-second views of spotted jumps and spins, together                   curacy over the full 205-name vocabulary.
                      Related Work                                 and Zhao 2025). We retain this rule-aligned routing and focus
Action quality assessment and figure-skating scoring.              on how rhythm is represented within PCS. Recent beat-aware
Program-level assessment. Long-form AQA systems for fig-           methods use audio to segment actions or tokenise audio and
ure skating and related judged sports model the complete           motion along detected beat boundaries (Wang, Wang, and
routine and regress its final marks (Xu et al. 2019; Zeng et al.   Chen 2025; Wang et al. 2026). Our branch instead transfers
2020; Xu, Zeng, and Zheng 2022). Later methods add com-            a phase-based rhythm representation from dance generation.
mentary, instructions, or language guidance, but still treat       It describes continuous position within the beat cycle rather
the final score as the main prediction target (Du et al. 2024;     than treating detected boundaries as the representation itself.
Zhou et al. 2024). Structured figure-skating assessment.
IRIS, LUSD-Net, and Mamba Pyramid expose intermedi-                                              Method
ate structure through action segments, localisation, element       Overview
categories, or element-level scores (Matsuyama, Kawaguchi,         Given a program video V and its accompanying music track
and Lim 2023; Ji et al. 2023; Wang, Wang, and Zhao 2025).          A, our framework outputs the predicted technical element
RCS comes closest to the official scoring path because it          score (TES) and program component score (PCS). Two
uses supplied element names to retrieve official BVs and           branches produce them: the TES branch receives only the
learns GOE from rubric text (Rai and Kovashka 2025). We            video, whereas the PCS branch receives both the video and
retain its separation of BV and GOE, but turn exact-name re-       its music track. Figure 2 shows how the two branches process
covery into a required visual task. RFSJ and FSBench com-          their respective inputs to predict TES and PCS.
plement this line through isolated-jump score annotations             A frozen video-language encoder maps V to a context
and multimodal technical analysis (Liu, Cheng, and Ikenaga         bank X c ∈ RT ×D and a detail bank X d ∈ R5T ×D . The
2023; Gao et al. 2025). Beyond figure skating, related AQA         former contains one embedding per second, while the latter
work also develops more interpretable forms of scoring (Yu         contains one embedding every 0.2 seconds. The TES branch
et al. 2021; Tang et al. 2020; Dong et al. 2026; Okamoto           follows the Spot–Spell–Score chain:
and Parmar 2024; Li and Leung 2026). These studies moti-
vate structured outputs, but our remaining gap is specific to                                Spot
                                                                                                       {︂                  }︂N̂
figure-skating rules. To our knowledge, no system recovers                             X c −−−→ Sˆ︁ = (t̂si , t̂ei , k̂i )      ,
                                                                                                                             i=1
exact names from complete-routine video and uses them to                                        Spell
drive the official BV lookup. Our pipeline makes the recov-                    ˆ︁ X , X ) −−−→ Cˆ︁ = {Ci }N̂ ,
                                                                              (S,    c     d
                                                                                                            i=1
ered name the link between visual recognition and scoring.                                 Score
                                                                               ˆ︁ X , X ) −−−−→ Eˆ︁ = {v̂i }N̂ ,
                                                                                   c   d                                               (1)
                                                                           (S,
                                                                            ˆ︁ C,
                                                                                                             i=1
Fine-grained recognition in time and structure. Time.                                             N̂
Fine-grained AQA and sports parsing decompose routines                                           ∑︂
                                                                                         TES
                                                                                         ˆ︃ =           v̂i .
into semantic steps; high-resolution spotting and temporal
                                                                                                  i=1
localisation resolve their boundaries (Xu et al. 2022, 2024;
Xu, Yin, and Peng 2025; Shao et al. 2020; Liu et al. 2021;         Here, N̂ denotes the fixed number of scoring elements se-
Xarles et al. 2024; Zhang, Wu, and Li 2022; Shi et al. 2023).      lected by Spot: N̂ = 12 for free skating and N̂ = 7 for a
This solves where an element occurs, whereas exact naming
                                                                   short program. The set Sˆ︁ contains these selected scoring ele-
requires evidence inside that interval. Temporal Foveation
                                                                   ments. Each scoring element i is represented by its predicted
builds on localised jumps and spins and rereads their inter-
vals at a sub-second rate without discarding program context.      start time t̂si , end time t̂ei , and coarse category k̂i . Given the
Structure. Vision-language models connect visual evidence          predicted execution interval [t̂si , t̂ei ], Spell returns Ci , a ranked
with text, and compositional recognition shares evidence           list of candidates for the element’s exact name. Score uses
through reusable parts (Radford et al. 2021; Wang et al. 2024;     Ci to retrieve the corresponding BV from the official table
Nagarajan and Grauman 2018; Huang et al. 2024). Ordered            and predicts GOE from the visual evidence of the element’s
label sets have also been studied, although neighbouring val-      execution. The retrieved BV and predicted GOE contribution
ues are still represented independently (Lin, Hu, and Jiao         are combined according to the official scoring rule to obtain
2025). These lines supply semantics, composition, and or-          v̂i , the predicted technical score of scoring element i.
der separately, but an exact skating name requires all three.           The PCS branch operates on the whole program and re-
A flat classifier hides these relationships. The Atom Patch        gresses the PCS value from the visual context and music.
retains text-prototype retrieval and adds shared components                                     PCS regression
together with rule-defined ordinal relations.                                        (X c , A) −−−−−−−−−→ PCS. ˆ︃                      (2)

Audio-visual modelling for program components.
Audio-visual learning exploits cross-modal correspondence          Spot
for source separation (Hu et al. 2025) and sound-source local-     “The technical panel finds each element as it happens.”
isation (Hu et al. 2026). Audio-visual figure-skating methods        Spot takes the context bank X c as input and outputs S,  ˆ︁
fuse music with visual features and rely on the fusion network     which contains the predicted start time, end time, and coarse
to learn their relation (Xia et al. 2023; Zeng and Zheng 2024;     category of each scoring element. The scoring elements
Xu et al. 2025). Mamba Pyramid instead separates a visual          considered in this work fall into three coarse categories:
TES stream from an audio-visual PCS stream (Wang, Wang,            K = {jump, spin, sequence}.
                                                                 Spot                           Spell                               Score
                                                         when & coarse type            fine-grained type                   look up BV & predict GOE
                                coarse features
program video                                                   temporal                                            base value (BV)     grade of execution
                                                ...
                                                                detector                                                                      (GOE)
                                                                                                                      1A     1.10
                                                                                                             look                                     reference
                                                                                                                      2A     3.30
                                                                                      Temporal                up                                            3A
                   frozen                                                                               3A            3A     8.00                 diff +1.0
ISU rulebook                                                                          Foveation
                                fine features                                                                                         this 3A
                 VL encoder
                                                                                                         best                                     compare
                                      ...                                                                                base
                                                                                     element-wise        match
   205 rule                                                                                                              value                    diff +0.0
  description                                                                      visual embedding
                                                                                                                                                  compare
 written from
                                text prototype                                                                            +BV
   the rules                                                                                                                                      diff -0.0
                                      ...                       Atom Patch                                              residual
                                                                                     cosine                            (learned)                  compare
                                                                                   similarity

                                     coarse features

  audio input       Acoustic                                                                                               Technical Element Score (TES)
                   Descriptor                                        gated audio-visual
                   Extraction        audio features                      attention
                                                                                                                         Program Component Score (PCS)


           from the rulebook                          learned                frozen encoder

Figure 2: Overview of the rule-aligned framework. The TES branch runs Spot, Spell, and Score from video alone, and a separate
PCS branch reads video and music.


   We use an ActionFormer-style anchor-free temporal de-                               df . We encode df as a normalised text prototype pf with the
tector (Zhang, Wu, and Li 2022) to localize elements from                              same frozen text encoder and normalisation as Equation (3).
X c . At each temporal location of its feature pyramid, the de-                        Let xi denote the normalised visual feature of scoring ele-
tector regresses the distances to the start and end boundaries                         ment i. Under the predicted coarse category k̂i , the candidate
of a candidate scoring element.                                                        set is Fi = {f ∈ F | coarse(f ) = k̂i }. We compute the
   For coarse classification, each category k ∈ K has one                              cosine similarities and rank the candidates as
rulebook-guided visual description dk . A frozen text encoder
maps dk to a normalized prototype pk . Given the normalised                                               si,f = ⟨xi , pf ⟩ ,          f ∈ Fi ,
visual feature zℓ,t at location t of pyramid level ℓ, its category                                          Ci = [fi,1 , fi,2 , . . .] ,                      (4)
score is the cosine similarity                                                                          si,fi,1 ≥ si,fi,2 ≥ · · · .
                 Etext (dk )                                                           Here, fi,r ∈ Fi is the candidate at rank r.
        pk =                   ,            sℓ,t,k = ⟨zℓ,t , pk ⟩ .          (3)
                ∥Etext (dk )∥2                                                           Figure 3 illustrates how Temporal Foveation constructs xi
We train the category scores with focal loss and the boundary                          and how the Atom Patch refines the text prototypes.
distances with Smooth L1 loss.                                                         Temporal Foveation. For each spotted jump or spin, we
                                                                                       construct two feature streams. The context stream uses the
Spell                                                                                  localisation features that encode the whole program at one
“. . . and calls its exact name, which fixes the element’s base                        hertz. The detail stream uses X d within the element’s execu-
value.”                                                                                tion interval. The detail tokens attend to the context tokens
   For each scoring element i, Spot predicts its execution                             to combine sub-second evidence with the temporal context
interval Ii = [t̂si , t̂ei ] and coarse category k̂i . The context                     established during localisation. We then concatenate the two
features within Ii are XIci . For jumps and spins, Spell also                          streams and apply one self-attention layer. A learnable token
uses the detail features XIdi . From these category-specific                           pools the resulting sequence into the element-level visual
visual features, Spell outputs Ci , a ranked list of candidate                         feature xi . Both streams receive positional encodings com-
fine categories, i.e. exact element names. The lists for all                           puted from their timestamps on a shared temporal coordinate
                                                                                       system. This allows the model to align each detail token with
scoring elements form Cˆ︁ = {Ci }N̂    i=1 . The fine-grained label                    its corresponding context token. Jumps and spins use both
set F contains 205 exact element names. Each name has a
                                                                                       streams, whereas step sequences use only the context stream.
corresponding BV in the official table.
   We formulate exact-name prediction as prototype retrieval                           Atom Patch. Neighbouring fine categories can have nearly
rather than conventional classification. For each fine category                        identical text descriptions. For example, the double Axel (2A)
f ∈ F, we construct a rulebook-guided visual description                               and triple Axel (3A) differ by one full rotation, although their
text descriptions may differ only in rotation count. A frozen      (a) Temporal Foveation
text encoder may therefore produce highly similar prototypes       Context, 1 Hz
that fail to reflect this visual difference. The left panel of                                    K, V
                                                                                   Proj.
Figure 4 visualises the pairwise cosine similarities among
                                                                                                              Cross-
all frozen text prototypes and directly shows this crowding.       Detail, 5 Hz            shared PE
                                                                                                             attention
Yet crowding is only part of the problem. These categories
                                                                                   Proj.
are not merely similar; they follow a rule-defined order. In                                       Q
particular, 3A is exactly one rotation above 2A rather than                                                                        Concat
an unrelated class. To represent both shared composition and
                                                                                                Learnable                       element
ordinal structure, we define a set of rule-guided atoms for         Self-attention                                             feature xi
                                                                                               query pooling
the fine categories. These atoms describe rotation counts,
technical levels, and other shared attributes. An Atom Patch
is a category-specific additive correction constructed from        (b) Atom Patch
these atoms.                                                        1 the problem                      2 the patch
   Each rule-guided atom a is assigned a learnable vector                                                    + 2θrot
θa ∈ RD , initialized to zero. Consider the rotation-count          2A:     2½ turns
                                                                                                       p2A
atom, whose learnable vector is θrot . Its numerical coefficient    3A:     3½ turns                                                  wider
is read directly from the exact element name. For 2A and 3A,                                                                          angle
                                                                   only one phrase differs             p3A
these coefficients are 2 and 3, respectively. Their rotation-                                                    + 3θrot
count contributions are                                                      p2A    nearly                θrot: rotation-count atom
                                                                             p3A    parallel
            ∆prot
              2A = 2θrot ,        ∆prot
                                    3A = 3θrot .            (5)
Thus, each additional rotation contributes one more copy of        Figure 3: The two mechanisms in Spell. (a) Temporal
the same learnable vector. The rotation-count term is one          Foveation fuses dense and coarse tokens on one shared time
component of the Atom Patch. We sum the contributions of           axis and pools them into xi . (b) The Atom Patch scales a
all relevant atoms to obtain the category-specific Atom Patch      shared rotation-count vector by the number of rotations.
∆pf . We then add this patch to the frozen text prototype:
                 p˜︁f = Norm(pf + α∆pf ) .                  (6)
                                                                   predicts the wrong exact name or when execution errors,
Here, α controls the patch magnitude. Since every atom vec-
                                                                   such as under-rotation or an incorrect take-off edge, alter the
tor starts at zero, the refined prototype initially equals the
                                                                   element’s BV. We therefore predict a BV residual ∆bi =
frozen text prototype.
                                                                   rBV (hi ) to account for this discrepancy.
Score                                                                 Score predicts execution grades and converts them to GOE
                                                                   points using ISU rules. Each element’s scoring feature hi
“Each element’s execution is then graded, and the program
                                                                   supports grade estimation through comparison with refer-
components are judged separately, to the music.”
                                                                   ence examples. References are training elements with the
Technical element score. For each scoring element i, Spot          same exact name, or of the same coarse category when no
provides its predicted execution interval Ii , and Spell pro-      such element exists. We estimate the grade from pairwise dif-
vides the ranked exact-name candidates Ci . We use the top-        ferences rather than direct regression. The pairwise head pre-
ranked name fi,1 to retrieve its table BV bi = B(fi,1 ). For       dicts δ(hi , hr ), the grade difference between element i and a
jumps, bi is instead the average of the table BVs of the top       randomly sampled reference r, whose annotated grades are
three candidates, weighted by their normalised confidences;        gi and gr . Each annotated grade averages the judges’ grades
the GOE base is weighted in the same way. The score of each        after discarding the highest and lowest. We train the pairwise
element contains a corrected BV and a GOE contribution.            head on both input orders, which uses gi − gr as the target
   Both terms are predicted from an element-level scoring          for (hi , hr ) and gr − gi for (hr , hi ). The pairwise regression
feature hi . For its visual input, Score selects one bank per      loss is as follows:
category: a temporal encoder processes XIdi for jumps and                                                                  2
spins, and XIci for step sequences. A second temporal encoder                     Lpair = [δ(hi , hr ) − (gi − gr )]
                                                                                                                               2
                                                                                                                                            (7)
processes the 2D pose features extracted by HRNet (Sun                                      + [δ(hr , hi ) − (gr − gi )] .
et al. 2019) from the same interval. These element-wise fea-
tures describe the execution itself, but they do not retain        At inference, we compare the element with ten fixed training
the element’s order or relative position within the program.       references chosen by the same rule. Each predicted difference
Such context is important for technical scoring. We there-         is added to the reference example’s known grade, and the
fore augment them with a condition vector that encodes the         results are averaged, giving the predicted grade ĝi .
element order, relative position, coarse category, and other          The rule factor mi applies the late-jump bonus (1.1) and
scoring-relevant attributes. The visual, pose, and condition       REP penalty (0.7) only to BV. GOE is 0.1βi ĝi , where βi
representations are concatenated and projected into hi .           excludes mi and uses the corrected BV, the highest-value
   The retrieved table BV bi may differ from the ground-truth      jump for combinations, or 5 for choreographic sequences
BV in the annotation. This discrepancy can arise when Spell        (International Skating Union 2018). The element-level score
                                                                  Free skating        Short program           Overall
            Method                                          SRCC↑         MSE↓     SRCC↑       MSE↓      SRCC↑        MSE↓
            Technical element score (TES)
            MS-LSTM (Xu et al. 2019)                         0.690       182.316    0.617      60.300     0.855       102.536
            GDLT (Xu, Zeng, and Zheng 2022)                  0.658       358.695    0.574     129.436     0.805       208.795
            TSA (Xu et al. 2022)                             0.483       604.143    0.444     175.810     0.545       324.079
            LUSD-Net (Ji et al. 2023)                        0.713       242.694    0.668      54.354     0.859       119.549
            Mamba Pyramid (Wang, Wang, and Zhao 2025)        0.762       131.115    0.774     581.852     0.784       425.828
            Ours                                             0.830       101.723    0.812      32.286     0.929        56.322
            Program component score (PCS)
            MS-LSTM (Xu et al. 2019)                         0.840        56.539    0.851      13.522     0.951       28.413
            GDLT (Xu, Zeng, and Zheng 2022)                  0.698       222.411    0.721     104.119     0.893       145.066
            TSA (Xu et al. 2022)                             0.604       516.520    0.610     188.907     0.520       302.312
            LUSD-Net (Ji et al. 2023)                        0.867        78.935    0.854      13.124     0.953       35.904
            Mamba Pyramid (Wang, Wang, and Zhao 2025)        0.777        70.420    0.768      18.444     0.926        36.436
            Ours                                             0.843       47.960     0.892       9.213     0.963       22.625

Table 1: Evaluation results on FineFS. We retrain every method on the same train/test split rather than reuse results from the
original papers. “Overall” pools both program types, and MSE is in the original score range.


and TES are                                                             We project ρt and add it to the time-aligned audio and visual
                        b̂i = bi + ∆bi ,                                tokens. The resulting audio tokens H a , visual tokens H v ,
                                                                        and a program-level score token sPCS are concatenated as
         v̂i = mi b̂i + GOE
                        ˆ︁ i ,      GOE
                                    ˆ︁ i = 0.1 βi ĝi ,                 H = [H a ; H v ; sPCS ]. Several gated joint-attention blocks
                                                           (8)          then fuse the two streams:
                                   N̂
                                  ∑︂
                        TES
                        ˆ︃ =            v̂i .
                                                                                                                (︁          )︁
                                                                           H ← H + Attn(LN(H)) ⊙ SiLU Wg LN(H) . (10)
                                  i=1
Importantly, during both training and inference, Score re-              The content-dependent gate controls how much of the jointly
ceives the actual predictions from Spot and Spell, rather than          attended update each token receives. After the final block,
ground-truth element intervals or names.                                the updated program-level token sPCS is passed through a
                                                                        regression head rPCS , which predicts PCS
                                                                                                              ˆ︃ = rPCS (sPCS ).
Program component score. PCS evaluates the program as
a whole. Its criteria cover how the movements and choreog-
raphy relate to the rhythm and structure of the accompanying                                   Experiments
music. We therefore use a separate program-level branch that            Setup
receives the visual context X c and music track A and pre-
                                                                        We evaluate on FineFS (Ji et al. 2023), a figure skating
dicts the scalar PCS.
                 ˆ︃ Generic audio features provide acoustic
                                                                        benchmark that provides raw program videos together with
and beat cues, but they do not explicitly indicate where each
                                                                        per-element codes, temporal boundaries, judge grades, and
movement occurs within a beat cycle. Inspired by DanceBa’s
                                                                        official TES and PCS. We use exactly the same train-test split
phase-based rhythm representation (Fan et al. 2025), we en-
                                                                        as Wang, Wang, and Zhao (2025).
code each visual token’s position within the musical beat
cycle for program-level figure-skating assessment.                         We report two evaluation metrics: SRCC and MSE. SRCC
   Let τt be the timestamp of visual token xct , and let βj and         is computed as follows:
βj+1 be its preceding and following beat times. We define                                        ∑︁                  ¯
                                                                                                    (ri − r̄)(r̂i − r̂)
its continuous progress within the beat as ut and form the                        SRCC = √︁∑︁ i             √︂∑︁             ,   (11)
rhythm representation ρt :                                                                       (ri − r̄)2              ¯2
                                                                                                                  (r̂i − r̂)
                                                                                                  i               i
                     τt − β j
             ut =             ,                                         where ri and r̂i are the true and predicted ranks of program i.
                   βj+1 − βj
                                                                        MSE is computed on the raw official scores, so it is measured
            ϕbt = 2πut ,                                                in squared score points and directly reflects the actual size of
                      (j mod 4) + ut                       (9)          the scoring error per program.
           ϕm
            t = 2π                        ,
                                  4
                                                                        Overall Scoring Results
            ρt = sin ϕbt , cos ϕbt , sin ϕm          m
                  [︁
                                            t , cos ϕt ,
                                  max
                                      ]︁                                Table 1 compares TES and PCS prediction on FineFS. Our
                 nt , dt , ōt , ot     .                               method achieves the best results in every TES column. For
Here, nt and dt describe the local beat count and distance to           PCS, it obtains the lowest MSE in all three settings and the
the nearest beat, while ōt and omax
                                 t   describe onset strength.           highest SRCC for short programs and overall.
                          Frozen text prototype                  Add Atom Patch                                           Overall     Jump          Spin           Sequence
                                                                                                1.00
                                                                                                                         Top Top Top Top Exact Family Exact Family
                                                                                                0.75
                                                                                                        Mechanism         1   3   1   3 code only code only
                                                                                                0.50

                                                                                                0.25
                                                                                                        Zero-shot       6.3 16.2 0.4 0.9 3.1            4.4    32.7     67.3
                                                                                                        FC head        51.7 77.2 36.2 61.8 69.8        90.0    61.9     99.0
                                                                                                0.00
                                                                                                        w/o Foveation 59.0 81.4 51.8 72.4 67.5         88.6    63.5     95.2
                                                                                                -0.25   w/o Atom Patch 59.8 79.1 50.8 70.3 68.4        88.5    70.2     98.7
                                                                                                -0.50   Ours           63.7 84.7 57.8 78.5 70.5        91.6    67.9     98.4
                                                                                                -0.75

                                                                                                -1.00
                                                                                                        Table 2: Spelling accuracy (%) on ground-truth FineFS test
                                                                                                        segments over 205 names. For spins and sequences, Exact
Figure 4: Pairwise cosine similarity among all 205 element                                              code includes the difficulty level; Family only ignores it.
prototypes w/o and w/ Atom Patch. Prototypes are ordered as
jumps (1–156), spins (157–200), and sequences (201–205).                                                                            Free skating           Short program
                                                                                                        Mechanism               SRCC↑        MSE↓          SRCC↑       MSE↓
                               Jump: Frozen text prototype            Jump: Add Atom Patch
                    1.0
                                                                                                        Spell-stage ablations
cosine similarity




                    0.8                                                                                 w/o retrieval           0.790        125.785       0.754       41.570
                    0.6
                                 Flip                                 Flip
                                                                                                        w/o Foveation           0.788        116.530       0.806       30.100
                    0.4
                                 Loop                                 Loop                              w/o Atom Patch          0.830        116.965       0.784       37.144
                                 Salchow                              Salchow
                                 Toe                                  Toe
                    0.2
                                 Lutz                                 Lutz
                                                                                                        Score-stage ablations
                    0.0                                                                                 w/o BV residual         0.826        105.996       0.812       33.517
                           1           2                3    4    1        2                3      4
                                      rotation count                      rotation count
                                                                                                        w/o reference           0.799        119.559       0.800       33.150
                               Spin: Frozen text prototype            Spin: Add Atom Patch              Ours                    0.830        101.723       0.812       32.286
                    1.0
cosine similarity




                    0.8
                                                                                                        Table 3: TES ablations on FineFS. The first block changes
                    0.6
                                 CCoSp                                CCoSp                             the Spell stage. For each variant, the Score stage is retrained
                                 FCSp                                 FCSp
                    0.4
                                 LSp                                  LSp                               with its own spelling outputs. The second block changes only
                    0.2          FSSp                                 FSSp
                                 CSSp                                 CSSp                              the Score stage and keeps the full spelling outputs fixed.
                    0.0
                           1           2                3    4    1        2                3      4
                                           spin level                          spin level
                                                                                                        classification head makes TES prediction less accurate for
Figure 5: Ordinal prototype geometry for jumps (top) and                                                both program types. Removing Temporal Foveation or Atom
spins (bottom) w/o and w/ Atom Patch. The horizontal axis is                                            Patch lowers overall spelling accuracy in Table 2, and remov-
rotation count for jumps and technical level for spins. Within                                          ing Atom Patch also lowers TES performance in Table 3.
each family, the vertical axis gives the cosine similarity of                                              The Score-stage ablations keep the full spelling outputs
each ordinal prototype to the prototype at value 1.                                                     fixed. Reference-based grading improves both metrics for
                                                                                                        both program types; BV correction reduces MSE for both and
                                                                                                        improves free-skating SRCC. Thus, BV lookup alone is not
Ablation and Representation Analysis                                                                    enough: correcting BV discrepancies and grading execution
                                                                                                        against references both improve TES prediction.
Prototype geometry. Figures 4 and 5 show how Atom
Patch changes the prototype space. The frozen prototypes in                                                                     Conclusion
Figure 4 remain broadly similar, whereas Atom Patch reveals
a clearer block structure. Figure 5 measures the similarity of                                          We presented a rule-aligned framework for figure-skating
each ordinal prototype (values 1 to 4) to the prototype at                                              assessment that follows the Spot–Spell–Score process for
value 1 within each family. The frozen curves remain high                                               TES (technical element score) and uses a separate audio-
and nearly flat. With Atom Patch, similarity decreases as                                               visual branch for PCS (program component score). Temporal
jump rotation count or spin level moves farther from the ref-                                           Foveation captures fine temporal information for exact-name
erence. The resulting geometry therefore reflects rule-defined                                          prediction, while the Atom Patch models the shared parts and
ordinal distance rather than arbitrary class separation.                                                ordinal relations among element names. These element-level
                                                                                                        outputs make each TES prediction easy to inspect through
Exact-name prediction and TES. Table 2 evaluates 205                                                    its predicted execution intervals, exact names, retrieved BVs,
names: 156 jumps, 44 spins, and 5 sequences. Zero-shot                                                  and predicted grades. Experiments on FineFS showed strong
retrieves the most cosine-similar text prototype within the                                             TES and PCS performance, with ablation results supporting
annotated coarse category using segment-averaged frozen                                                 the contributions of retrieval, Temporal Foveation, and Atom
video features. Its accuracy is low. The fully connected clas-                                          Patch. The current evaluation is limited to FineFS and its 205-
sification head gives lower overall spelling accuracy than                                              name vocabulary. Future work will study how the framework
retrieval. Table 3 also shows that using the fully connected                                            generalises to other datasets and rulebook versions.
                   Acknowledgments                                ment Network for Action Quality Assessment. In Proceed-
This project is partially supported by an Amazon Research         ings of the 31st ACM International Conference on Multime-
Award, EPSRC Doctoral Landscape Award (DLA) Collab-               dia (ACM MM), 8590–8597.
orative Studentships with Industry, and Allsee Technologies       Li, Y.; and Leung, H. 2026. FineGrade: A Rule-Consistent
Ltd. Computations in this research were partially performed       Scoring Framework for Fine-Grained Action Quality As-
using the Baskerville Tier 2 HPC service, which was funded        sessment. In Proceedings of the IEEE/CVF Conference on
by the EPSRC and UKRI through the World Class Labs                Computer Vision and Pattern Recognition Findings (CVPR
scheme (EP/T022221/1) and Digital Research Infrastruc-            Findings), 8258–8267.
ture programme (EP/W032244/1), operated by Advanced               Lin, D.; Hu, H.; and Jiao, J. 2025. What Time Tells Us? An
Research Computing at the University of Birmingham.               Explorative Study of Time Awareness Learned from Static
                                                                  Images. Transactions on Machine Learning Research.
                        References                                Liu, S.; Zhang, A.; Li, Y.; Zhou, J.; Xu, L.; Dong, Z.; and
Ding, Y.; Zhang, S.; Liu, S.; Zhang, J.; Chen, W.; Duan,          Zhang, R. 2021. Temporal Segmentation of Fine-Grained Se-
H.; Dong, B.; and Sun, T. 2024. 2M-AF: A Strong Multi-            mantic Action: A Motion-Centered Figure Skating Dataset.
Modality Framework for Human Action Quality Assessment            In Proceedings of the AAAI Conference on Artificial Intelli-
with Self-Supervised Representation Learning. In Proceed-         gence, 2163–2171.
ings of the 32nd ACM International Conference on Multime-         Liu, S.-L.; Ding, Y.-N.; Yan, G.; Zhang, S.-F.; Zhang, J.-
dia (ACM MM), 1564–1572.                                          R.; Chen, W.-Y.; and Xu, X.-H. 2023. Fine-Grained Action
Dong, X.; Liu, X.; Li, W.; Adeyemi-Ejeye, A.; and Gilbert,        Analysis: A Multi-Modality and Multi-Task Dataset of Fig-
A. 2026. UIL-AQA: Uncertainty-Aware Clip-Level Inter-             ure Skating. arXiv preprint arXiv:2307.02730.
pretable Action Quality Assessment. International Journal         Liu, Y.; Cheng, X.; and Ikenaga, T. 2023. A Figure Skat-
of Computer Vision, 134. Article 24.                              ing Jumping Dataset for Replay-Guided Action Quality As-
Du, Z.; He, D.; Wang, X.; and Wang, Q. 2024. Learning             sessment. In Proceedings of the 31st ACM International
Semantics-Guided Representations for Scoring Figure Skat-         Conference on Multimedia (ACM MM), 2437–2445.
ing. IEEE Transactions on Multimedia, 26: 4987–4997.              Matsuyama, H.; Kawaguchi, N.; and Lim, B. Y. 2023.
Fan, C.; Guan, J.; Zhao, X.; Xu, D.; Lin, Y.; Ye, T.; Feng, P.;   IRIS: Interpretable Rubric-Informed Segmentation for Ac-
and Pan, H. 2025. Align Your Rhythm: Generating Highly            tion Quality Assessment. In Proceedings of the 28th In-
Aligned Dance Poses with Gating-Enhanced Rhythm-Aware             ternational Conference on Intelligent User Interfaces (IUI),
Feature Representation. In Proceedings of the IEEE/CVF            368–378.
International Conference on Computer Vision (ICCV).               Nagarajan, T.; and Grauman, K. 2018. Attributes as Op-
Gao, R.; Liu, X.; Hu, Z.; Xing, B.; Xia, B.; Yu, Z.; and          erators: Factorizing Unseen Attribute-Object Compositions.
Kälviäinen, H. 2025. FSBench: A Figure Skating Bench-             In Proceedings of the European Conference on Computer
mark for Advancing Artistic Sports Understanding. In Pro-         Vision (ECCV), 169–185.
ceedings of the IEEE/CVF Conference on Computer Vision            Okamoto, L.; and Parmar, P. 2024. Hierarchical NeuroSym-
and Pattern Recognition (CVPR).                                   bolic Approach for Comprehensive and Explainable Action
Hu, H.; Lin, D.; Hou, Y.; Li, H.; Chang, H. J.; and Jiao,         Quality Assessment. In Proceedings of the IEEE/CVF Con-
J. 2026. Whence the Voice? Self-supervised Dual-source            ference on Computer Vision and Pattern Recognition Work-
Audio-Visual Localisation via Selective Convergence. In           shops (CVPRW).
Computer Vision – ECCV 2026, volume 17064 of Lecture              Radford, A.; Kim, J. W.; Hallacy, C.; Ramesh, A.; Goh,
Notes in Computer Science, 210–228. Springer.                     G.; et al. 2021. Learning Transferable Visual Models from
Hu, H.; Lin, D.; Huang, Q.; Hou, Y.; Chang, H. J.; and Jiao,      Natural Language Supervision. In Proceedings of the Inter-
J. 2025. Audio-Visual Separation with Hierarchical Fusion         national Conference on Machine Learning (ICML).
and Representation Alignment. In Proceedings of the British       Rai, A.; and Kovashka, A. 2025. Rubric-Constrained Figure
Machine Vision Conference (BMVC).                                 Skating Scoring. In Proceedings of the IEEE/CVF Winter
Huang, S.; Gong, B.; Feng, Y.; Chen, X.; Fu, Y.; Liu, Y.; and     Conference on Applications of Computer Vision (WACV),
Wang, D. 2024. Troika: Multi-Path Cross-Modal Traction            9105–9113.
for Compositional Zero-Shot Learning. In Proceedings of           Shao, D.; Zhao, Y.; Dai, B.; and Lin, D. 2020. FineGym: A
the IEEE/CVF Conference on Computer Vision and Pattern            Hierarchical Video Dataset for Fine-Grained Action Under-
Recognition (CVPR), 24005–24014.                                  standing. In Proceedings of the IEEE/CVF Conference on
International Skating Union. 2018. Single & Pair Skating:         Computer Vision and Pattern Recognition (CVPR), 2616–
Scale of Values, Levels of Difficulty and Guidelines for Mark-    2625.
ing Grade of Execution, Season 2018/19. Technical Report          Shi, D.; Zhong, Y.; Cao, Q.; Ma, L.; Li, J.; and Tao, D. 2023.
Communication No. 2168, International Skating Union. Cor-         TriDet: Temporal Action Detection with Relative Boundary
rected June 25, 2018.                                             Modeling. In Proceedings of the IEEE/CVF Conference on
Ji, Y.; Ye, L.; Huang, H.; Mao, L.; Zhou, Y.; and Gao, L.         Computer Vision and Pattern Recognition (CVPR), 18857–
2023. Localization-Assisted Uncertainty Score Disentangle-        18866.
Sun, K.; Xiao, B.; Liu, D.; and Wang, J. 2019. Deep High-          on Pattern Analysis and Machine Intelligence, 47(8): 6242–
Resolution Representation Learning for Human Pose Esti-            6255.
mation. In Proceedings of the IEEE/CVF Conference on               Xu, J.; Yin, S.; Zhao, G.; Wang, Z.; and Peng, Y. 2024.
Computer Vision and Pattern Recognition (CVPR).                    FineParser: A Fine-Grained Spatio-Temporal Action Parser
Tang, Y.; Ni, Z.; Zhou, J.; Zhang, D.; Lu, J.; Wu, Y.; and Zhou,   for Human-Centric Action Quality Assessment. In Proceed-
J. 2020. Uncertainty-Aware Score Distribution Learning for         ings of the IEEE/CVF Conference on Computer Vision and
Action Quality Assessment. In Proceedings of the IEEE/CVF          Pattern Recognition (CVPR), 14628–14637.
Conference on Computer Vision and Pattern Recognition              Yu, X.; Rao, Y.; Zhao, W.; Lu, J.; and Zhou, J. 2021. Group-
(CVPR), 9839–9848.                                                 Aware Contrastive Regression for Action Quality Assess-
Wang, F.; Wang, Q.; and Chen, D. 2025. From Beats to               ment. In Proceedings of the IEEE/CVF International Con-
Scores: A Multi-Modal Framework for Comprehensive Fig-             ference on Computer Vision (ICCV).
ure Skating Assessment. In Proceedings of the IEEE/CVF             Zeng, L.-A.; Hong, F.-T.; Zheng, W.-S.; Yu, Q.-Z.; Zeng, W.;
Conference on Computer Vision and Pattern Recognition              Wang, Y.-W.; and Lai, J.-H. 2020. Hybrid Dynamic-Static
Workshops (CVPRW), 5951–5960.                                      Context-Aware Attention Network for Action Assessment in
Wang, F.; Wang, Q.; and Zhao, P. 2025. Learning Long-              Long Videos. In Proceedings of the 28th ACM International
Range Action Representation by Two-Stream Mamba Pyra-              Conference on Multimedia (ACM MM), 2526–2534.
mid Network for Figure Skating Assessment. In Proceedings          Zeng, L.-A.; and Zheng, W.-S. 2024. Multimodal Action
of the 33rd ACM International Conference on Multimedia             Quality Assessment. IEEE Transactions on Image Process-
(ACM MM).                                                          ing, 33: 1600–1613.
Wang, L.; Zhu, J.; Wang, H.; and Li, X. 2026. BEATSCORE:           Zhang, C.-L.; Wu, J.; and Li, Y. 2022. ActionFormer: Lo-
Beat-Synchronous Contrastive Alignment and Event-Centric           calizing Moments of Actions with Transformers. In Pro-
Grading for Long-Term Sports Assessment. Sensors, 26(7):           ceedings of the European Conference on Computer Vision
2157.                                                              (ECCV), 492–510.
Wang, P.; Bai, S.; Tan, S.; Wang, S.; Fan, Z.; Bai, J.; Chen,      Zhou, K.; Li, J.; Cai, R.; Wang, L.; Zhang, X.; and Liang, X.
K.; Liu, X.; Wang, J.; Ge, W.; Fan, Y.; et al. 2024. Qwen2-        2024. CoFInAl: Enhancing Action Quality Assessment with
VL: Enhancing Vision-Language Model’s Perception of the            Coarse-to-Fine Instruction Alignment. In Proceedings of the
World at Any Resolution. arXiv preprint arXiv:2409.12191.          33rd International Joint Conference on Artificial Intelligence
Xarles, A.; Escalera, S.; Moeslund, T. B.; and Clapés,             (IJCAI), 1771–1779.
A. 2024. T-DEED: Temporal-Discriminability Enhancer
Encoder-Decoder for Precise Event Spotting in Sports
Videos. In Proceedings of the IEEE/CVF Conference
on Computer Vision and Pattern Recognition Workshops
(CVPRW).
Xia, J.; Zhuge, M.; Geng, T.; Fan, S.; Wei, Y.; He, Z.; and
Zheng, F. 2023. Skating-Mixer: Long-Term Sport Audio-
Visual Modeling with MLPs. In Proceedings of the AAAI
Conference on Artificial Intelligence.
Xu, A.; Zeng, L.-A.; and Zheng, W.-S. 2022. Likert Scoring
with Grade Decoupling for Long-Term Action Assessment.
In Proceedings of the IEEE/CVF Conference on Computer
Vision and Pattern Recognition (CVPR).
Xu, C.; Fu, Y.; Zhang, B.; Chen, Z.; Jiang, Y.-G.; and Xue, X.
2019. Learning to Score Figure Skating Sport Videos. IEEE
Transactions on Circuits and Systems for Video Technology,
30(12): 4578–4590.
Xu, H.; Ke, X.; Wu, H.; Xu, R.; Zhu, Y.; and Guo, W.
2025. Language-Guided Audio-Visual Learning for Long-
Term Sports Assessment. In Proceedings of the IEEE/CVF
Conference on Computer Vision and Pattern Recognition
(CVPR).
Xu, J.; Rao, Y.; Yu, X.; Chen, G.; Zhou, J.; and Lu, J. 2022.
FineDiving: A Fine-Grained Dataset for Procedure-Aware
Action Quality Assessment. In Proceedings of the IEEE/CVF
Conference on Computer Vision and Pattern Recognition
(CVPR), 2949–2958.
Xu, J.; Yin, S.; and Peng, Y. 2025. Human-Centric Fine-
Grained Action Quality Assessment. IEEE Transactions
