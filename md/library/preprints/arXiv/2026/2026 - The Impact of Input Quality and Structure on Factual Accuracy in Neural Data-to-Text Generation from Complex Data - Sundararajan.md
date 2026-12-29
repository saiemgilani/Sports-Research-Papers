<!-- source: library/preprints/arXiv/2026/2026 - The Impact of Input Quality and Structure on Factual Accuracy in Neural Data-to-Text Generation from Complex Data - Sundararajan.pdf -->
<!-- item: https://arxiv.org/abs/2612.42120 -->
<!-- authors: Barkavi Sundararajan -->
<!-- machine conversion from the stored PDF via pdftotext, 2026-12-29; equations, tables and figures are NOT preserved - consult the PDF for those -->

# The Impact of Input Quality and Structure on Factual Accuracy in Neural Data-to-Text Generation from Complex Data

                                         The Impact of Input Quality and Structure on
                                           Factual Accuracy in Neural Data-to-Text
                                               Generation from Complex Data
arXiv:2612.42120v1 [cs.CL] 25 Dec 2026




                                                           Barkavi Sundararajan




                                                    A dissertation submitted in partial fulfilment
                                                        of the requirements for the degree of
                                                               Doctor of Philosophy
                                                                        of the
                                                              University of Aberdeen.




                                                         Department of Computing Science




                                                                        2026

Declaration

No portion of the work contained in this document has been submitted in support of an application
for a degree or qualification of this or any other university or other institution of learning. All
verbatim extracts have been distinguished by quotation marks, and all sources of information have
been specifically acknowledged.




Signed:




Date: 2026

Abstract

Data-to-text generation produces natural language text from structured data, such as tables and
event logs, and is commonly used in accuracy-critical domains, such as weather forecasts, clinical
summaries, and financial reports. Neural language models generate fluent text from such data, but
their output can contain hallucinations (factual errors), which are statements that the data does not
support. As these models continue to improve, these errors are becoming subtler and harder to
detect. Automatic metrics provide a single score for each output and do not identify individual
errors. In contrast, human annotators can detect these subtle errors by marking each error span
in the output and assigning it to a specific category, which provides a more detailed evaluation of
factual accuracy. This error annotation protocol was developed for basketball box score summaries,
and it had not been tested on other data-to-text inputs.
     Research on improving output quality has focused more on the model’s training and architec-
ture than on its input. A few earlier studies reduced errors by removing noise from input-reference
pairs in the training data, but they relied on datasets with a fixed schema, such as the slot-value pairs
of the E2E dataset. The effect of input quality and structure on factual errors is less understood for
complex inputs that are long, varied in their schema, or both.
     This thesis keeps the model fixed and examines the input as a source of factual errors in two
domains of increasing complexity: Politics (Wikipedia tables from the ToTTo dataset, which vary
in their schema) and Sports (NBA basketball play-by-play data, which are also long). In both
domains, human annotators marked and categorised factual errors using an adapted annotation
protocol, and reached high agreement in specific error categories in all three studies. The detailed
error analysis of ToTTo Politics outputs found that many factual errors occurred on specific inputs
with recurring problems, such as non-atomic cells (one cell lists several values) or missing context.
A follow-up study applied interventions to improve input quality in the same domain, reducing
the error count by 46% to 76% across four models on 40 selected challenging samples. It also
revealed a pattern of unresolved errors tied to how inputs were structured, which motivated a study
of event-level NBA play-by-play data, a richer input. Two large language models (LLMs) generated
180 paragraph-level game summaries from three input structures: unstructured, row-structured,
and JSON. Human error annotation showed that JSON input reduced the error rate (errors per
100 words) by 68% and 62% for the two LLMs compared with unstructured input, and that input
structure had a greater effect on factual errors than the choice of model. A supplementary study
found that LLM judges, which followed the same protocol as the human annotators, agreed with
them only moderately on error spans and less on error categories.
     These results show that improving the quality and structure of the input reduces factual errors
in both domains, without any change to the model. This suggests that the input deserves the same
attention as the model. As some factual errors remained, improving the input is a first step towards
factual accuracy rather than a full answer to the hallucination problem.

Acknowledgements

I would like to thank my PhD supervisors and everyone who supported me while I worked on
this thesis. Thank you, Dr Yaji Sripada, for always bringing my focus back to the data, for your
results-first approach to writing papers, for the opportunities to work with MSc and BSc students on
projects related to my research, and for taking the time to answer my questions on broader topics in
NLP. Thank you, Prof. Ehud Reiter, for helping me keep my research scope clear and focused, for
your emphasis on high-quality human evaluation, for encouraging me to publish papers, and for
your quick support whenever I needed your advice. I am immensely grateful to you both for your
constant support and for the opportunity to learn from pioneers of NLG whose rule-based systems
showed their real-world impact decades ago.
     I would like to thank Dr Bruce Scharlau, who supervised my MSc IT project at the University
of Aberdeen, for encouraging me to apply for a PhD and for suggesting that I contact my supervisors.
I also thank Prof. Brian Logan, Dr Ruizhe Li, Dr Marco Palomino, and Dr Lu Yin, the internal
examiners for my first- and second-year vivas, for their constructive feedback. I sincerely thank my
thesis examiners, Dr Dimitra Gkatzia and Dr Yulong Chen, for taking the time to read my thesis and
for the constructive discussion during my final viva. Their detailed feedback helped me strengthen
the final version of this thesis.
     I have been fortunate to work with many great researchers during my PhD. Thank you, Dr
Craig Thomson, for our collaboration on detecting errors in human-authored summaries and
verifying reported errors, our discussions on boundary cases in error categories, your detailed
feedback on my papers and this thesis, and, most importantly, your time annotating outputs for
my studies. Thank you, Adarsa Sivaprasad, for your help with the annotations, our collaboration
on a position paper, and your friendship and support. Thank you, Dr David Howcroft, for your
valuable feedback on my paper submissions and on a thesis chapter, and for our collaboration on a
short paper. I also thank Javier Corbelle González and Chris Moorhead for their time and help with
the annotations. I am grateful to Rebecca, Tuanjie, Nikhil, Rahul, and Tejas for their work on the
ToTTo, E2E, NBA, and NHL datasets, and for the constructive discussions we shared along the way.
     I am grateful for other opportunities I had during my PhD. I thank the Scottish Informatics
and Computer Science Alliance (SICSA) for travel funding to present my work at INLG 2025, and
NAACL 2024 for supporting my participation as a student volunteer, which allowed me to present
my paper there. As an Alan Turing Institute PhD intern, I collaborated with PhD researchers and
experienced data scientists in industry. I thank the Alan Turing Institute for this opportunity to
broaden my skills, for the chance to present and discuss my research with other PhD researchers,
and for its workshops and events, including sessions with Amazon and Scale AI, coding activities,
and AI UK. I also thank the Ministry of Justice for the chance to apply my PhD skills to unstructured

ACKNOWLEDGEMENTS                                                                                 5

offender assessment data, with human validation in the loop to improve the LLM outputs, to present
this work to other UK government departments, and to take part in other learning and development
activities. Thanks to Dr Yuanyi Zhu, Stephen Jobling, Dr Caroline Tudor, and others at the Ministry
of Justice. This experience also shaped my PhD, as it showed me how important the quality of the
input data and human validation are in real-world applications.
     I am grateful to the CLAN NLP reading group for our many critical discussions, which helped
me understand the field better. I thank everyone who gave me feedback on my paper submissions
and reviewed parts of my thesis chapters. I also thank the ML reading group and the postgraduate
research team of the School of Natural and Computing Sciences at the University of Aberdeen. I
am thankful to the anonymous reviewers of my papers, whose comments helped strengthen this
work. I also thank the wider INLG research community, whose papers, discussions, and ideas
shaped the qualitative focus of this thesis.
     Thank you, Debinal, Ruilin, and Simone, for helping me find my way through the first year of
my PhD. To Mengxuan, Yujun, Thompson, Arpita, and other PhD students, thank you for all I have
learnt from your work and for your friendship. To my friends outside the PhD, Rozina, Sharika,
Charu, Varsha, Alagesh, Shravan, Rahul, and Avril, thank you for the many conversations that made
these years easier.
     To my late father, my first teacher, thank you for teaching me calculus and trigonometry,
nurturing my learning, and always supporting me as I pursued my interests. I miss you dearly. To
Amma, thank you for the endless calls that never let me feel far from home, for your unconditional
love and support, and for always being my go-to person. To my sister, thank you for being there for
me and for encouraging me to achieve my goals. I also want to thank my in-laws for their continued
support throughout my PhD.
     Finally, to my best friend and partner, Jay, thank you for being there for me for more than a
decade, for pushing me to achieve more, and for believing in me more than I believe in myself.
This PhD would not have been possible without your support. To my dear son, Kalkin, you have
grown up alongside this PhD, from sitting on my lap while I wrote my first paper to the young boy
you are today. Thank you for your patience and for reminding me every day what matters most.

Contents


List of Abbreviations                                                                              14

List of Datasets and Systems                                                                       16

1   Introduction                                                                                   17
    1.1   Context . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .    17
    1.2   Research Questions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .     18
          1.2.1    Human Error Annotation Methodology . . . . . . . . . . . . . . . . . .          18
          1.2.2    Input Quality . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .   19
          1.2.3    Input Structure . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .   19
          1.2.4    LLM-as-a-Judge . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      19
    1.3   Thesis Contributions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .     20
    1.4   Thesis Overview . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      20

2   Background                                                                                     22
    2.1   Data-to-Text Generation . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      22
          2.1.1    Definitions and Scope . . . . . . . . . . . . . . . . . . . . . . . . . . .     22
          2.1.2    Rule-based NLG Systems . . . . . . . . . . . . . . . . . . . . . . . . .        23
          2.1.3    Statistical and Hybrid Approaches . . . . . . . . . . . . . . . . . . . . .     30
          2.1.4    Neural Language Models . . . . . . . . . . . . . . . . . . . . . . . . . .      32
    2.2   Datasets and Input Characteristics/Properties . . . . . . . . . . . . . . . . . . .      40
          2.2.1    Why Input Quality, Complexity, and Structure Matter . . . . . . . . . . .       41
          2.2.2    Input Representations in Data-to-Text Datasets . . . . . . . . . . . . . .      42
    2.3   Evaluation of Data-to-Text NLG Systems . . . . . . . . . . . . . . . . . . . . .         47
          2.3.1    Automatic Metric-based Evaluation . . . . . . . . . . . . . . . . . . . .       48
          2.3.2    Human evaluation . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      49
          2.3.3    LLM-as-a-Judge . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      51
    2.4   Conclusion . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .     52

3   Evaluation Methodology                                                                         54
    3.1   Hallucination and Factual Errors . . . . . . . . . . . . . . . . . . . . . . . . . .     54
    3.2   Limitations of Existing Evaluation Practices . . . . . . . . . . . . . . . . . . . .     56
          3.2.1    Reference-based Evaluation Metrics . . . . . . . . . . . . . . . . . . . .      56
          3.2.2    Reference-free Evaluation Metrics . . . . . . . . . . . . . . . . . . . . .     56

C ONTENTS                                                                                            7

         3.2.3   Benchmarks and Shared Tasks . . . . . . . . . . . . . . . . . . . . . . .          57
   3.3   Human Error Annotation Protocol . . . . . . . . . . . . . . . . . . . . . . . . .          57
         3.3.1   Error Categories . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .       58
         3.3.2   Span marking and counting errors . . . . . . . . . . . . . . . . . . . . .         61
         3.3.3   Differences with the original protocol . . . . . . . . . . . . . . . . . . .       62
         3.3.4   Annotation Procedure . . . . . . . . . . . . . . . . . . . . . . . . . . .         64
   3.4   LLM-as-a-Judge . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .         64
   3.5   Summary . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .        65

4 Analysing Factual Errors Missed by Automatic Metrics                                              66
   4.1   ToTTo Dataset . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      67
         4.1.1   Related work on ToTTo . . . . . . . . . . . . . . . . . . . . . . . . . .          68
   4.2   Models . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .       69
   4.3   Metric Based Evaluation . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .        70
   4.4   Results . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .    71
         4.4.1   WORD errors . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .        73
         4.4.2   NAME errors . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .        75
         4.4.3   NUMBER errors . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .          76
         4.4.4   DATE-DIMENSION errors . . . . . . . . . . . . . . . . . . . . . . . .              77
         4.4.5   OTHER, CONTEXT, NOT-CHECKABLE, and NON-ENGLISH errors .                            78
   4.5   Agreement between annotators . . . . . . . . . . . . . . . . . . . . . . . . . . .         79
   4.6   Discussion and Conclusion . . . . . . . . . . . . . . . . . . . . . . . . . . . . .        80

5 Addressing Input Problems in the ToTTo Dataset                                                   82
   5.1   Pilot Study . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      83
         5.1.1   Models . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .       83
         5.1.2   Error Annotation . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .       84
         5.1.3   Results . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .      85
   5.2   Input Problems . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .       86
         5.2.1   Generic Input Problems . . . . . . . . . . . . . . . . . . . . . . . . . .         86
         5.2.2   Politics Domain-Specific Input Problems . . . . . . . . . . . . . . . . .          87
   5.3   Main Study . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .       87
         5.3.1   Models . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .       87
         5.3.2   Input Transformation . . . . . . . . . . . . . . . . . . . . . . . . . . . .       88
   5.4   Results . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .    96
         5.4.1   Model-Specific Results for Different Input Problems . . . . . . . . . . .          98
         5.4.2   Inter-annotator Agreement . . . . . . . . . . . . . . . . . . . . . . . . .        99
   5.5   Discussion . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 101
   5.6   Conclusion . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 102

6 The Impact of Input Structure on LLM Summaries of Complex NBA Data                               104
   6.1   Introduction . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 104
         6.1.1   Research Questions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 105

C ONTENTS                                                                                         8

    6.2   NBA Game Data and Input Structures . . . . . . . . . . . . . . . . . . . . . . . 106
          6.2.1   NBA Game Data . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 106
          6.2.2   Game Summaries . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 107
          6.2.3   Three Input Structures . . . . . . . . . . . . . . . . . . . . . . . . . . . 108
    6.3   Experimental Setup for the Main Study . . . . . . . . . . . . . . . . . . . . . . 110
          6.3.1   Game Selection Criteria . . . . . . . . . . . . . . . . . . . . . . . . . . 110
          6.3.2   Model Details . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 110
          6.3.3   Annotation Protocol . . . . . . . . . . . . . . . . . . . . . . . . . . . . 111
          6.3.4   Hypotheses . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 112
    6.4   Main Study: Results from Human Evaluation . . . . . . . . . . . . . . . . . . . 113
          6.4.1   Analysis by Total Number of Errors . . . . . . . . . . . . . . . . . . . . 113
          6.4.2   Two-way Repeated measures ANOVA . . . . . . . . . . . . . . . . . . . 113
          6.4.3   Post hoc Tests . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 114
          6.4.4   Analysis by Error Category . . . . . . . . . . . . . . . . . . . . . . . . . 115
          6.4.5   Inter-annotator Agreement . . . . . . . . . . . . . . . . . . . . . . . . . 118
          6.4.6   NBA play-by-play game summaries: rich but challenging to annotate . . 119
    6.5   Discussion . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 121
          6.5.1   Input Structure . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 121
          6.5.2   Models . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 122
          6.5.3   Importance of the Prompt . . . . . . . . . . . . . . . . . . . . . . . . . 123
    6.6   Conclusion for the Main Study . . . . . . . . . . . . . . . . . . . . . . . . . . . 123
    6.7   Supplementary Study: LLM-as-a-Judge Evaluation . . . . . . . . . . . . . . . . 124
          6.7.1   Related Work . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 124
          6.7.2   Experimental Setup . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 125
          6.7.3   LLM Judge Models . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 126
          6.7.4   Annotation Procedure . . . . . . . . . . . . . . . . . . . . . . . . . . . 127
    6.8   Supplementary Study Results: Play-by-Play Data . . . . . . . . . . . . . . . . . 128
          6.8.1   Error Span Overlap . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 129
          6.8.2   Error Categories . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 130
          6.8.3   Input Structure . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 131
          6.8.4   Summary-Level Agreement . . . . . . . . . . . . . . . . . . . . . . . . 132
          6.8.5   Qualitative Analysis . . . . . . . . . . . . . . . . . . . . . . . . . . . . 133
    6.9   Supplementary Study Results: Box-Score Data . . . . . . . . . . . . . . . . . . 135
          6.9.1   Error Span Overlap . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 135
          6.9.2   Error Categories . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 136
    6.10 Discussion . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 138
    6.11 Conclusion . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 139

7   Conclusion                                                                                  141
    7.1   Answers to the Research Questions . . . . . . . . . . . . . . . . . . . . . . . . . 141
    7.2   Implications of the Findings . . . . . . . . . . . . . . . . . . . . . . . . . . . . 142
    7.3   Limitations . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 143

C ONTENTS                                                                                       9

   7.4   Future Work . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 144

A Supplementary Details for Chapter 5                                                         162
   A.1 LATTICE Model Details . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 162
   A.2 Input Transformation . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 163

B Supplementary details for Chapter 6                                                         165
   B.1 NBA Teams . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 165
   B.2 Summary Generation Prompt . . . . . . . . . . . . . . . . . . . . . . . . . . . . 165
   B.3 Additional Annotated Summaries . . . . . . . . . . . . . . . . . . . . . . . . . . 167
   B.4 LLM-Judge Sampled Games . . . . . . . . . . . . . . . . . . . . . . . . . . . . 168
   B.5 LLM-Judge Prompts . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 168
   B.6 False Positives Compared with the Human Annotation . . . . . . . . . . . . . . 174
   B.7 Review Interface for LLM-Judge Spans . . . . . . . . . . . . . . . . . . . . . . 174

C Annotation Studies and Ethics                                                               176
   C.1 ToTTo Annotation Study . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 176
   C.2 NBA Annotation Study . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 176

List of Tables

 1.1   Content chapters and the publications . . . . . . . . . . . . . . . . . . . . . . .       20

 2.1   Weather data and wind forecast text from SUMTIME-MOUSAM . . . . . . . . .                 26
 2.2   Common input types in data-to-text generation . . . . . . . . . . . . . . . . . .         43
 2.3   Common automatic metrics in NLG . . . . . . . . . . . . . . . . . . . . . . . .           48

 3.1   Error categories used in each study . . . . . . . . . . . . . . . . . . . . . . . . .     58
 3.2   Distinguishing overlapping error categories . . . . . . . . . . . . . . . . . . . .       61

 4.1   Standard automatic metric scores . . . . . . . . . . . . . . . . . . . . . . . . . .      70
 4.2   Additional automatic metric scores . . . . . . . . . . . . . . . . . . . . . . . . .      71
 4.3   Manual error analysis of four model outputs on ToTTo Politics . . . . . . . . . .         72
 4.4   Inter-annotator agreement (Cohen’s κ) across error categories       . . . . . . . . . .   80

 5.1   Comparison of the error analysis and the pilot study . . . . . . . . . . . . . . . .      83
 5.2   Fine-tuning configuration for T5-base and T5-large on ToTTo . . . . . . . . . . .         84
 5.3   Pilot study results . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .   85
 5.4   Human-annotated error counts for T5, before and after input transformation . . .          96
 5.5   Human-annotated error counts for T5 and Llama 2, before and after input transfor-
       mation . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .    97
 5.6   No-error and omission counts, before and after transformation . . . . . . . . . .         97
 5.7   Fleiss’ kappa agreement among three annotators on 60 samples . . . . . . . . . . 100

 6.1   Player statistics in an NBA game: box score and play-by-play . . . . . . . . . . 106
 6.2   Generation LLM specifications . . . . . . . . . . . . . . . . . . . . . . . . . . . 111
 6.3   Total errors and normalised error rates . . . . . . . . . . . . . . . . . . . . . . . 113
 6.4   Descriptive statistics of normalised error rates . . . . . . . . . . . . . . . . . . . 113
 6.5   ANOVA and Tukey HSD results for error rates . . . . . . . . . . . . . . . . . . . 114
 6.6   Two-way repeated measures ANOVA by error type . . . . . . . . . . . . . . . . 117
 6.7   NBA study: human inter-annotator agreement by error category . . . . . . . . . 119
 6.8   Design of the supplementary study . . . . . . . . . . . . . . . . . . . . . . . . . 126
 6.9   Span-level agreement between each LLM judge and the human annotation (play-
       by-play) . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 131
 6.10 Category-level agreement between LLM judges and the human annotation (play-
       by-play) . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 132
 6.11 Span-level agreement by input structure (play-by-play) . . . . . . . . . . . . . . 133

L IST OF TABLES                                                                              11

   6.12 Errors per 100 words by input structure . . . . . . . . . . . . . . . . . . . . . . 133
   6.13 Rank correlation between human and LLM judge error rates by input structure . . 134
   6.14 Found and missed human error spans in the box-score summaries . . . . . . . . . 135
   6.15 Span- and category-level agreement between each LLM judge and the human
        annotation (box score) . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 136
   6.16 Agreement by error category on box-score summaries . . . . . . . . . . . . . . . 137

   A.1 Sample-level counts for T5 and additional models (ToTTo) . . . . . . . . . . . . 162
   A.2 Individual error counts by category for T5 and additional models (ToTTo) . . . . 162

   B.1 The 30 NBA team names . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 165
   B.2 Ten games used in the LLM-judge study . . . . . . . . . . . . . . . . . . . . . . 168
   B.3 LLM Judges’ false positives by error category . . . . . . . . . . . . . . . . . . . 174

List of Figures

 2.1   BabyTalk NLG system output . . . . . . . . . . . . . . . . . . . . . . . . . . .        24
 2.2   Rule-based pipeline . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .   26
 2.3   Document planning output and text from RoadSafe . . . . . . . . . . . . . . . .         28
 2.4   One-hot versus dense word embeddings . . . . . . . . . . . . . . . . . . . . . .        33
 2.5   Attention alignment heatmap for English-to-French translation . . . . . . . . . .       36
 2.6   Encoder-decoder architecture of the original Transformer . . . . . . . . . . . . .      37
 2.7   An E2E sample with two reference texts . . . . . . . . . . . . . . . . . . . . . .      44
 2.8   A WikiBio training data sample . . . . . . . . . . . . . . . . . . . . . . . . . .      44
 2.9   A WebNLG sample . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .       44
 2.10 A ToTTo example requiring numerical reasoning . . . . . . . . . . . . . . . . .          45
 2.11 Orlando Magic box score (partial) . . . . . . . . . . . . . . . . . . . . . . . . .      46
 2.12 Detroit Pistons box score (partial) . . . . . . . . . . . . . . . . . . . . . . . . .    46
 2.13 Excerpt of row-structured play-by-play input . . . . . . . . . . . . . . . . . . .       47

 3.1   Hallucination in abstractive summarisation on XSum . . . . . . . . . . . . . . .        55
 3.2   Example text with error annotations . . . . . . . . . . . . . . . . . . . . . . . .     60

 4.1   A ToTTo input-output pair . . . . . . . . . . . . . . . . . . . . . . . . . . . . .     67
 4.2   WORD error: example one . . . . . . . . . . . . . . . . . . . . . . . . . . . . .       73
 4.3   WORD error: example two . . . . . . . . . . . . . . . . . . . . . . . . . . . . .       74
 4.4   WORD error: example three . . . . . . . . . . . . . . . . . . . . . . . . . . . .       74
 4.5   NAME error: example one . . . . . . . . . . . . . . . . . . . . . . . . . . . . .       75
 4.6   NAME error: example two . . . . . . . . . . . . . . . . . . . . . . . . . . . . .       75
 4.7   NUMBER error: example one . . . . . . . . . . . . . . . . . . . . . . . . . . .         76
 4.8   NUMBER error: example two . . . . . . . . . . . . . . . . . . . . . . . . . . .         76
 4.9   NUMBER error: example three . . . . . . . . . . . . . . . . . . . . . . . . . . .       77
 4.10 DATE-DIMENSION error example . . . . . . . . . . . . . . . . . . . . . . . .             77
 4.11 OTHER error example . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .        78
 4.12 CONTEXT error example . . . . . . . . . . . . . . . . . . . . . . . . . . . . .          78
 4.13 NOT-CHECKABLE error example . . . . . . . . . . . . . . . . . . . . . . . . .            79

 5.1   Input problems in the ToTTo Politics data. . . . . . . . . . . . . . . . . . . . . .    87
 5.2   Zero-shot prompts for the L LAMA 2 models . . . . . . . . . . . . . . . . . . . .       89
 5.3   Non-atomic input cells: before and after transforming the input . . . . . . . . . .     91
 5.4   Insufficient input: before and after transforming the input . . . . . . . . . . . . .   91

L IST OF F IGURES                                                                              13

   5.5   Complex input: before and after transforming the input . . . . . . . . . . . . . .    92
   5.6   Long table and nested headers: before and after transforming the input . . . . . .    93
   5.7   Uninformative header: before and after transforming the input . . . . . . . . . .     94
   5.8   List and ordering of leader names: partially resolved example . . . . . . . . . . .   95
   5.9   List and ordering of leader names: unresolved example . . . . . . . . . . . . . .     95
   5.10 Errors, omissions, and error-free outputs before and after transforming the input .    99
   5.11 Example of insufficient input: CONTEXT versus ADDITION boundary case . . 100

   6.1   Excerpt from a professional game recap . . . . . . . . . . . . . . . . . . . . . . 107
   6.2   Excerpt of the row-structured play-by-play input . . . . . . . . . . . . . . . . . . 109
   6.3   JSON representation of a play-by-play event . . . . . . . . . . . . . . . . . . . . 109
   6.4   Excerpt of the unstructured play-by-play input . . . . . . . . . . . . . . . . . . . 110
   6.5   Stratified random sampling of NBA games . . . . . . . . . . . . . . . . . . . . . 111
   6.6   Average error rates by error type and input structure . . . . . . . . . . . . . . . . 116
   6.7   Partial game summaries with error annotations under three input structures . . . . 120
   6.8   Human error spans found and accepted for each LLM judge . . . . . . . . . . . 129

   B.1 LLM generation prompt for NBA play-by-play summaries . . . . . . . . . . . . 166
   B.2 Additional partial game summaries with error annotations . . . . . . . . . . . . . 167
   B.3 LLM judges’ prompt for play-by-play summaries . . . . . . . . . . . . . . . . . 171
   B.4 LLM judges’ prompt for box-score summaries . . . . . . . . . . . . . . . . . . . 173
   B.5 Interface for reviewing partial span overlaps . . . . . . . . . . . . . . . . . . . . 175

   C.1 Participant information sheet for the ToTTo annotation studies . . . . . . . . . . 177
   C.2 Consent form for the ToTTo annotation studies . . . . . . . . . . . . . . . . . . . 178
   C.3 ToTTo annotation instructions . . . . . . . . . . . . . . . . . . . . . . . . . . . . 179
   C.4 Example annotation from the ToTTo marking guidelines . . . . . . . . . . . . . . 180
   C.5 NBA participant information sheet (page 1) . . . . . . . . . . . . . . . . . . . . 181
   C.6 NBA participant information sheet (page 2) . . . . . . . . . . . . . . . . . . . . 182
   C.7 NBA consent form . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 183
   C.8 Example annotation from the NBA guidelines . . . . . . . . . . . . . . . . . . . 183

List of Abbreviations

ACL Association for Computational Linguistics

ANOVA analysis of variance

API application programming interface

ARR ACL Rolling Review

BERTScore Bidirectional Encoder Representations from Transformers Score

BLEU Bilingual Evaluation Understudy

BLEURT Bilingual Evaluation Understudy with Representations from Transformers

BPE byte-pair encoding

chrF character n-gram F-score

CO content ordering

CNBC Consumer News and Business Channel

CS content selection

CSL Computer Speech & Language

ESPN Entertainment and Sports Programming Network

F1 harmonic mean of precision and recall

FP32 32-bit floating point

GB gigabyte

GEM Generation, Evaluation, and Metrics

GloVe Global Vectors for Word Representation

GPS Global Positioning System

GRU gated recurrent unit

HEDS Human Evaluation Datasheet

HSD Honestly Significant Difference (Tukey’s test)

HPC high-performance computing

HTML HyperText Markup Language

L IST OF F IGURES                                                               15

INLG International Natural Language Generation

JSON JavaScript Object Notation

LLM large language model

LoRA Low-Rank Adaptation

LSTM long short-term memory

METEOR Metric for Evaluation of Translation with Explicit ORdering

MLP multi-layer perceptron

MQM Multidimensional Quality Metrics

NBA National Basketball Association

NFL National Football League

NHL National Hockey League

NLG natural language generation

NLI natural language inference

NAACL North American Chapter of the Association for Computational Linguistics

NWP numerical weather prediction

PARENT Precision And Recall of Entailed N-grams from the Table

PEFT parameter-efficient fine-tuning

QCET Quality Criteria for Evaluation Taxonomy

RG relation generation

RLHF reinforcement learning from human feedback

RNN recurrent neural network

ROUGE Recall-Oriented Understudy for Gisting Evaluation

seq2seq sequence-to-sequence

XML Extensible Markup Language

List of Datasets and Systems

BabyTalk rule-based NLG system generating summaries of neonatal intensive care data (clinical
domain)

C4 Colossal Clean Crawled Corpus (used to pre-train T5 model)

E2E End-to-End NLG Challenge dataset (restaurant domain)

GPU graphics processing unit

RoadSafe rule-based NLG system generating road ice weather forecasts for winter road mainte-
nance (weather domain)

RotoWire dataset of NBA box scores paired with game summaries (basketball domain)

SaferDrive rule-based NLG system generating weekly driving-feedback reports from telematic
data (driving domain)

SportSett NBA game data paired with human-written summaries, a corrected version of RotoWire
(basketball domain)

SUMTIME-METEO parallel corpus of numerical weather data and human-written marine fore-
casts (weather domain)

SUMTIME-MOUSAM rule-based NLG system generating marine weather forecasts (weather
domain)

SuperGLUE benchmark of language understanding tasks, the harder successor to GLUE (General
Language Understanding Evaluation)

ToTTo open-domain table-to-text benchmark dataset (Wikipedia tables)

WebNLG benchmark dataset of DBpedia RDF triples paired with texts (multiple domains)

WikiBio dataset of Wikipedia biography infoboxes paired with texts (biography domain)

WMT Workshop on Statistical Machine Translation (shared-task benchmark for machine transla-
tion)

Chapter 1


Introduction


1.1     Context
Neural data-to-text generation produces natural language text from non-linguistic input, such as
database tables, sensor data, or event logs (Gatt and Krahmer, 2018), using end-to-end neural
models (Wiseman et al., 2017a). Earlier rule-based systems controlled the content and wording
of the output text through separate modules for document planning, microplanning, and surface
realisation (Reiter, 2007), whereas an end-to-end neural model learns to map the input directly
to text from pairs of input and reference text in a training dataset, which gives less control over
what the model states (Puduppully et al., 2019). Although neural models remove the need for the
hand-crafted rules of earlier systems and generate fluent text, they can produce hallucinations, which
misrepresent the input or introduce information not present in the input (Maynez et al., 2020). This
thesis uses factual accuracy to mean faithfulness to the input data; it refers to hallucinated content
as a factual error, which is a span of the output text that the input does not support, regardless of
whether the span is true in the world (Section 3.3).
      Hallucination is often attributed to the model, but factual errors can also come from the input.
The principle of “garbage in, garbage out” suggests that the quality of the output depends on the
quality of the input. Dušek et al. (2019) showed that semantic noise in the E2E training data,
where the reference texts did not match the input, led to errors in the output, and that cleaning the
data reduced these errors. Wang (2019) found that many RotoWire reference summaries contained
content not grounded in the input box scores, and that training on a purified version of the dataset
improved the fidelity of the output. Both studies improved the alignment between the input and
the reference texts in the training data. Research using common open-source datasets1 has made it
possible to examine and compare data-to-text models, but these datasets often draw their inputs
from sources compiled for other purposes, such as Wikipedia tables. As these sources were not
designed for data-to-text generation, their input tables may need to be converted into a standard
tabular form before a model can express their content faithfully. This thesis uses input quality to
refer to problems in the input that can lead to factual errors in the output, such as incomplete or
non-standard content.
      In addition to input quality, the input varies in its complexity. Rule-based systems (Sec-
tion 2.1.2) generated text from complex input, such as numerical weather forecast data in SumTime
(Sripada et al., 2002) and sensor data from neonatal intensive care in BabyTalk (Portet et al., 2009),
  1 E2E and RotoWire are open-source datasets (Section 2.2.2).

1.2. R ESEARCH Q UESTIONS                                                                             18

and performed signal analysis and data interpretation before planning the text (Reiter, 2007). While
neural models have improved the fluency of generated text, they have been developed and evaluated
mainly on datasets with much shorter inputs, such as a few slots in E2E (Novikova et al., 2017),
up to seven triples in WebNLG (Gardent et al., 2017a), and a single table with highlighted cells
in ToTTo (Parikh et al., 2020). Such datasets require little signal analysis or data interpretation,
as the content of the input is largely aligned with the reference text (Thomson, 2022). Although
each ToTTo input is a single table, the tables vary in their schema, structure, and domain. Input
complexity here refers to the extent to which the input is long or schema-rich, or both (Section 2.2.1).
ToTTo tables are complex in their schema, and NBA play-by-play logs, with hundreds of events per
game, are complex in both their length and their schema, as they combine numerical scores with
event descriptions from which the model must derive scoring runs and lead changes.
      The input also varies in its structure. Large language models (LLMs) can now take long input,
such as a full NBA play-by-play log, in a single prompt (Section 2.1.4), so how the input is presented
to the model becomes a design choice. Data-to-text datasets use different input representations,
such as feature–value pairs, RDF triples, tables, and semi-structured data logs (Section 2.2.2), and
the same facts can be presented in more than one of these representations. Input structure refers to
the form in which the input is presented to the model.

1.2      Research Questions
Text generated from data can improve human decision-making compared with graphical presen-
tations of the same information, especially when text and graphics are combined (Gkatzia et al.,
2016). Such text is often used to inform decisions in accuracy-critical domains, such as road
ice weather forecasts for winter road maintenance (Turner et al., 2008a), clinical summaries for
neonatal intensive care (Portet et al., 2009), and comments on stock market prices (Murakami et al.,
2017). An error in a single number, name, or event detail can be misleading even when the rest of
the text is correct. The aim of this thesis is to reduce factual errors in neural data-to-text generation
by improving the quality of the input and selecting an appropriate input structure, and to evaluate
these errors through span-level error annotation. The research questions address how to evaluate
these errors reliably (RQ1), how the quality and structure of the input affect them (RQ2 and RQ3),
and whether LLM judges agree with human annotation (RQ4).
1.2.1    Human Error Annotation Methodology
Motivation: As neural output has become more fluent, its factual errors have become subtler
and more difficult to detect with automatic metrics (Sundararajan et al., 2022; Ito et al., 2025).
Such metrics, whether reference-based or reference-free, return a single score for the whole output
(Section 2.3.1). Human annotators mark each error as a span, which can be a single word, a number,
or a phrase, and assign it a category, so that factual errors can be located and classified. The protocol
of Thomson et al. (2023) was developed for basketball summaries generated from box scores,
which aggregate statistics for each player, and its reliability on other inputs, such as Wikipedia
tables in ToTTo and event-level NBA play-by-play data, had not been tested.

        RQ1: How can an error annotation protocol be adapted for human evaluation to
        reliably identify and categorise factual errors that automatic metrics could miss in
        data-to-text outputs?

1.2. R ESEARCH Q UESTIONS                                                                           19

     Chapter 3 sets out the evaluation methodology of this thesis. Chapters 4 and 5 apply it in the
human evaluation of ToTTo outputs, and Chapter 6 applies it in the human evaluation of NBA game
summaries.
1.2.2     Input Quality
Motivation: Earlier work reduced factual errors by cleaning the training data and retraining the
models (Dušek et al., 2019; Wang, 2019). The cleaning of Dušek et al. (2019) relied on the eight
consistent slot types of E2E, whereas the 754 ToTTo Politics validation inputs contain 892 distinct
column headers. The human evaluation in Chapter 4 found that many factual errors in ToTTo
outputs occur on inputs that are not in a standard tabular form, such as non-atomic cells (where one
cell lists several values) or missing context (where the input leaves out cells that the output depends
on). The effect of transforming such inputs on factual errors had not been examined in this dataset.

        RQ2: To what extent do input-quality interventions that convert a non-standard input
        into a standard tabular form reduce factual errors in neural data-to-text outputs?

     These interventions split non-atomic values, complete missing cells, expand uninformative
values, and flatten nested headers. Chapter 5 examines this research question on the ToTTo Politics
domain.
1.2.3     Input Structure
Motivation: The input-quality interventions in Chapter 5 did not remove errors caused by the order
of named entities and sentence-form content in the input, as these problems concern the structure
of the input rather than its quality. LLMs2 can take the same facts as unstructured text, as rows,
or as JSON key–value objects, and the choice of serialisation has been shown to affect the quality
of generated text (Kawarada et al., 2024). The effect of input structure on the number and type of
factual errors in summaries generated from complex input, such as NBA play-by-play data, was not
known.

        RQ3: How does the input structure, whether row-structured, JSON, or unstructured,
        impact the factual error rates and error types in complex data-to-text summaries?

     The main study of Chapter 6 examines this research question on NBA play-by-play data.
1.2.4     LLM-as-a-Judge
Motivation: Human error annotation gives detailed insight into factual errors, but it requires
considerable time and attention to detail. Each summary of NBA play-by-play data took 30 to 60
minutes to annotate, and up to 90 minutes for some. LLM judges are increasingly used to evaluate
generated text (Song et al., 2024; Kasner et al., 2026), which raises the question of whether judges
that follow the protocol adapted in RQ1 agree with human annotators on individual error spans and
categories in complex data-to-text summaries.

        RQ4: To what extent do LLM judges agree with human annotation of factual errors in
        complex data-to-text summaries when they follow the same error annotation protocol
        as the human annotators?
  2 LLMs are also neural models (Section 2.1.4).

1.3. T HESIS C ONTRIBUTIONS                                                                          20

      The supplementary study of Chapter 6 (Section 6.7) examines this research question on NBA
summaries generated from play-by-play and box-score data, comparing the judges’ agreement with
human annotation by error span, error category, and input structure.

1.3       Thesis Contributions
The main contributions of this thesis follow the research questions:

RQ1 The thesis adapts a span-level error annotation protocol from basketball box-score sum-
       maries to Wikipedia tables and NBA play-by-play data (Chapter 3). It shows that human
       annotators reach high agreement with the adapted protocol in specific error categories across
       all three studies, and that the marked error spans and categories reveal the input problems
       behind many factual errors (Chapters 4 to 6).

RQ2 The thesis identifies input problems in heterogeneous tables, such as non-atomic cells and
       missing context (Chapter 4). It shows that converting the input into a standard tabular form
       reduces factual errors across several models without retraining them (Chapter 5).

RQ3 The thesis compares unstructured, row-structured, and JSON input for summaries of
       complex NBA play-by-play data (Chapter 6). It shows that structured input, and JSON in
       particular, leads to fewer factual errors, and that the choice of input structure affects factual
       errors more than the choice between the two LLMs. The structured play-by-play data is
       publicly released.

RQ4 The thesis compares LLM judges with human error annotation by error span, error
       category, and input structure (Chapter 6). It shows that the judges’ agree with human
       annotators moderately on error spans and less on error categories, so they can support human
       annotation in specific tasks, such as flagging candidate error spans, but cannot yet replace it.

1.4       Thesis Overview
The thesis is organised into the background chapter (Chapter 2), the content chapters (Chapters 3
to 6), and the concluding chapter (Chapter 7). Table 1.1 outlines the content chapters.

Chapter #      Paper                                                            Publication
      3        Evaluating Factual Accuracy in Complex Data-to-Text              CSL, 2023
               (Thomson et al., 2023)
      4        Error Analysis of ToTTo Table-to-Text Neural NLG                 GEM, 2022
               Models (Sundararajan et al., 2022)
      5        Improving Factual Accuracy of Neural Table-to-Text               NAACL, 2024
               Output by Addressing Input Problems in ToTTo
               (Sundararajan et al., 2024)
      6        Input Matters: Evaluating Input Structure’s Impact on LLM        INLG, 2025
               Summaries of Sports Play-by-Play (Sundararajan et al.,
               2025) (main study)
      6        LLM judges (supplementary study)                                 Not published yet

             Table 1.1: Content chapters and the publications on which they are based.

1.4. T HESIS OVERVIEW                                                                            21

     Chapter 2 reviews data-to-text generation (rule-based systems, statistical and hybrid systems,
and neural models), the characteristics of input (quality, complexity, and structure) and the input
representations used in data-to-text datasets, and the evaluation of its output (automatic metrics
and human evaluation). Chapter 3 sets out the error annotation protocol used throughout the thesis.
Chapter 4 analyses the factual errors of neural models on the ToTTo Politics subset and identifies
the input problems behind them. Chapter 5 applies input quality interventions to address these
problems and examines their effect on factual errors. These ToTTo studies were conducted in 2022
and 2023 with neural models that could take only shorter inputs. Chapter 6 shifts to the more
complex NBA play-by-play data, which LLMs can take in a single prompt, and examines the effect
of input structure on factual errors, with a supplementary study of LLM judges. Chapter 7 answers
the research questions and discusses the implications, limitations, and directions for future work.
Publications
The content chapters are based on the publications listed in Table 1.1. The author of this thesis is
the first author of the papers on which Chapters 4 to 6 are based, and a co-author of Thomson et al.
(2023), which informed the error annotation protocol in Chapter 3. The supplementary study of
LLM judges in Chapter 6 has not yet been published.

Chapter 2


Background

Natural Language Generation (NLG) systems use artificial intelligence and natural language
processing techniques to automatically generate fluent, coherent, and accurate text in natural
language (e.g., English, Chinese, Arabic) from underlying representations of information (Reiter
and Dale, 2000; Reiter, 2025). NLG systems generate text either from linguistic inputs in text-to-text
tasks, such as summarisation, machine translation, or from non-linguistic inputs in data-to-text tasks,
such as generating descriptions from tabular data, structured records, RDF (Resource Description
Framework) triples, and multimodal inputs such as image captioning (Erdem et al., 2022). While
the boundaries between these settings are not always well-defined (Gatt and Krahmer, 2018), this
thesis specifically focuses on data-to-text generation in English.
      The structure of this chapter is as follows: Section 2.1 reviews the foundations of data-to-text
generation, from traditional pipeline architectures to neural generation models. Section 2.2 provides
an overview of commonly used tabular datasets in prior work, including the ToTTo Wikipedia
tabular dataset discussed in Chapter 4 and Chapter 5. It then introduces the complex NBA1 play-
by-play data examined in Chapter 6. It then discusses how inputs are represented in different
datasets. Section 2.3 describes approaches to evaluating data-to-text output through automatic
metrics, human evaluation, and LLM-as-a-Judge. Section 2.4 summarises the chapter and positions
this thesis within the reviewed work.

2.1      Data-to-Text Generation
2.1.1     Definitions and Scope
Data-to-text generation automatically generates natural-language descriptions from non-linguistic
inputs such as database tables, sensor data, or event logs (Reiter, 2007; Gatt and Krahmer, 2018).
Such structured data is used across numerous application domains, including medical diagnosis
(Pauws et al., 2018), financial reporting (Zhu et al., 2023), weather forecasting (Sripada et al., 2002;
Upadhyay and Massie, 2022), and sports summaries (Wiseman et al., 2017a; Thomson et al., 2020a;
Sundararajan et al., 2025).
Input (Data)
Across these application domains, NLG systems represent the information required for decision-
making in structured or semi-structured form, serving as inputs to data-to-text generation. The
input may be a table, as in ToTTo, a set of records such as the NBA box score data in RotoWire,
   1 Throughout this thesis, the terms National Basketball Association or NBA refer only to the professional basketball

league in North Americahttps://www.nba.com/news/about.

2.1. DATA - TO -T EXT G ENERATION                                                                  23

slot-value pairs such as the restaurant attributes in E2E, or triples that link two entities through a
relation, as in WebNLG.
     The NLG literature often uses the terms data-to-text and table-to-text interchangeably, with no
universally agreed distinction between them. In practice, table-to-text refers to generation from
tabular inputs, such as rows and columns describing entities and their attributes, as in the ToTTo
dataset, an English dataset that pairs highlighted cells in Wikipedia tables with a one-sentence
description (Parikh et al., 2020). While data-to-text is used more broadly for generation from
structured or semi-structured inputs, including graph-based representations such as RDF and
knowledge graphs, as well as other meaning representations. For example, the WebNLG challenge
uses sets of DBpedia triples as input and requires systems to verbalise them as one or more
sentences (Gardent et al., 2017b). Meaning representations encode semantic content in a form
suitable for generation. In the E2E restaurant domain dataset, each input is a dialogue act made
up of slot-value pairs (Novikova et al., 2017). The Methodius system (Stevens-Guille et al., 2020)
works at the discourse level instead: its meaning representations are content plans that encode
rhetorical relations. Section 2.2 describes these input types and their datasets in more detail.
     In this thesis, table-to-text refers specifically to generation from tabular inputs (Chapters 4
and 5), whereas data-to-text is used as the broader term for other structured or semi-structured
inputs. ,
Output (Text)
The textual outputs produced by data-to-text systems vary considerably in length and discourse
complexity. Some tasks require short, single-sentence descriptions of fewer than 20 words; e.g.,
restaurant descriptions in the E2E dataset (Novikova et al., 2017) and Wikipedia table descriptions
in ToTTo (Parikh et al., 2020) and HiTab (Cheng et al., 2022). More complex settings generate
paragraph-level summaries that aggregate across multiple entities and attributes, typically around
300 words long, such as NBA box-score summaries (Wiseman et al., 2017a; Thomson et al.,
2020a). Detailed game reports generated from NBA play-by-play event logs may exceed 500 words
(Sundararajan et al., 2025).
     The longer the output, the more input facts a system has to select, order, and put into words,
and the harder it becomes to keep the text coherent across sentences (Wiseman et al., 2017a). In
rule-based systems (see section 2.1.2), separate modules handle content selection and discourse
planning by deciding what information to include and how to organise it into a coherent text (Reiter
and Dale, 2000). In neural systems (see section 2.1.4), end-to-end models find this challenging
because a single network maps the structured input straight to text, with no separate step for
deciding what to say or in what order. These models often struggle with content selection, ordering,
and maintaining document-level coherence. These limitations have motivated the development of
architectures that incorporate content planning and macro planning for sports game summaries
(Puduppully et al., 2019; Puduppully and Lapata, 2021).
2.1.2       Rule-based NLG Systems
This section examines the architectural paradigms by which NLG systems have traditionally been
implemented.
     Early data-to-text systems predominantly relied on rule-based approaches. In these systems,
generation knowledge is encoded through rules, templates, and domain ontologies to convert

2.1. DATA - TO -T EXT G ENERATION                                                                    24

structured input data into natural-language text. Linguists and domain experts help to craft these
rules to capture domain-specific knowledge, conventions, and linguistic patterns.
     Most rule-based NLG systems follow the pipeline architecture described by Reiter (2007),
which divides the generation process into a sequence of stages. Each stage takes the previous stage’s
output, from raw data to text, so developers can design and maintain generation logic separately for
different linguistic decisions. Figure 2.2 shows a schematic overview of this pipeline architecture.
     The BabyTalk family of systems (Reiter et al., 2008) generates textual summaries of Neonatal
Intensive Care Unit (NICU) data for different audiences, including clinicians, nurses, and parents.
These systems include BT-45 (Portet et al., 2009), which produces summaries of the most recent
approximately 45 minutes of clinical activity to support real-time decision making by medical staff;
BT-Nurse (Hunter et al., 2012), which generates structured shift-handover reports for nurses; and
BT-Family (Mahamood and Reiter, 2011), which produces daily summaries intended for parents.
All three systems use the same pipeline, but they interpret the input data differently and write
for readers with different levels of clinical knowledge. BabyTalk systems process heterogeneous
inputs, including time-series physiological signals (e.g., heart rate and blood pressure), structured
information about clinical events (e.g., equipment settings and drug administration), and free-text
notes written by medical staff. Among these, an extract of BT-45 output reproduced from Reiter
(2025) is shown in Figure 2.1.


     By 11:00 the baby had been hand-bagged a number of times causing 2 successive
     bradycardias. She was successfully re-intubated after 2 attempts. The baby was sucked
     out twice. At 11:02 FIO2 was raised to 79%.

     Figure 2.1: Example BT-45 output reproduced from Reiter (2025). Bradycardia denotes an
     episode of slow heart rate, and FIO2 refers to the fraction of inspired oxygen setting on the
     ventilator (Portet et al., 2009).



     This example shows that even a short clinical summary needs several stages. To produce it,
BT-45 has to identify relevant events (such as the bradycardias) from noisy physiological data, put
them in order, and then express them in clinical language. The exact implementation may differ
from one system to another; most data-to-text pipelines consist of five components: the first four
are responsible for what is said and how it is structured, while the fifth renders those decisions as
grammatical text (Reiter, 2025):

    • Signal Analysis processes raw input data to detect relevant patterns, trends, or events. In
      the above BT-45 example, the procedure involves filtering noise in physiological time-series
      data and identifying clinically significant changes. For instance, sensor readings may display
      spurious spikes or drops due to a temporary loss of contact when an infant kicks or is picked
      up, momentarily dislodging the sensor from the skin. These anomalies must be identified and
      removed to ensure the system focuses on genuine physiological changes (Reiter, 2025). After
      removing noise, the module identifies important patterns and events, for example, detecting a
      sequence of spikes in mean blood pressure, and computes importance scores for each event
      (Portet et al., 2009), which are then passed to subsequent stages for interpretation.

2.1. DATA - TO -T EXT G ENERATION                                                                  25

    • Data Interpretation transforms processed signals into communicable insights by applying
      domain knowledge to the candidate events identified during signal analysis. Two main
      operations are performed in Portet et al. (2009): abstraction, which groups related low-level
      events into higher-level descriptions (e.g., individual spikes grouped into a sequence, or
      successive intubation and extubation actions interpreted as re-intubation); linking, which
      infers relationships between events, such as causal or temporal associations (e.g., hand-
      bagging causing successive bradycardias). In BT-45, these operations are implemented using
      more than one hundred expert rules.

    • Document Planning takes the events and links produced in the previous stage and makes two
      key decisions: content selection (which events to communicate) and document structuring
      (how to organise them into a coherent narrative) (Reiter, 2025). In BT-45 (Portet et al., 2009),
      the importance scores computed during signal analysis drive content selection: a key-event
      algorithm identifies the highest-importance events, creates a paragraph around each, and adds
      explicitly linked or co-temporal events to that paragraph. The output is a document-plan
      tree: each node represents a selected event, and each edge carries a rhetorical relations such
      as cause, include, or reason. The algorithm orders events within each paragraph by their
      relationship to the key event, so directly linked events come before co-temporal ones.

    • Microplanning makes the linguistic decisions that determine how the selected content is
      expressed in text. Three sub-tasks are distinguished (Reiter, 2025): lexical choice selects
      words to express domain concepts (e.g., mapping a ventilator setting increase to the verb
      ‘raised’); referring expression generation determines how entities are identified across the
      discourse (e.g., ‘the baby’ on the first mention and ‘she’ thereafter); and aggregation decides
      how related facts are packaged into sentences. In BabyTalk, these decisions are also sensitive
      to the target audience, with clinical terminology used for medical staff and simpler language
      for parents.

    • Surface Realisation generates grammatically correct text from the microplanner’s output. It
      applies syntax such as verb agreement and tense, and it handles morphology and orthography
      such as pluralisation and punctuation. This stage makes no content or structural decisions
      and only renders the upstream ones as well-formed text. SimpleNLG (Gatt and Reiter, 2009)
      is one library built for this stage.

     The following systems illustrate how the pipeline was adapted to different real-world domains.
Weather forecast text. Sripada et al. (2002) developed a rule-based NLG system in the SumTime
project to generate marine weather forecasts from Numerical Weather Prediction (NWP) data for
offshore oilrig staff. To support knowledge acquisition for the SUMTIME-MOUSAM (Sripada
et al., 2004), Sripada et al. (2002) analysed a parallel corpus of 1,045 human-written forecasts
paired with the corresponding meteorological time-series data. Table 2.1 illustrates this process by
showing the NWP wind data input to the system for 12 June 2002 alongside the forecast generated
from it.
     The system follows the pipeline architecture shown in Figure 2.2, with document planning,
microplanning, and surface realisation stages. Its rules come from knowledge acquisition work with

2.1. DATA - TO -T EXT G ENERATION                                                                                          26




                        Ontology /                                          Control Data (user
                         Domain                                            settings to edit data)
                        Knowledge


                                  Concepts




                        Signal             Data              Document             Micro-             Surface      Output
                       Analysis       Interpretation         Planning            Planning           Realisation    Text




      Input Data
        (tables /                            External Reasoner (e.g.,
     time-series /                              spatial, temporal)
       event logs)




    Figure 2.2: General rule-based data-to-text pipeline architecture abstracted from example
    NLG systems such as SumTime (Sripada et al., 2004), RoadSafe (Turner et al., 2008b), and
    BabyTalk (Portet et al., 2009).




                Time              Wind Dir                  Wind Spd 10m                        Wind Spd 50m
                03:00                 SW                                 9.0                            11.0
                06:00                  W                                10.0                            12.0
                09:00                  W                                11.0                            14.0
                12:00                WSW                                10.0                            12.0
                15:00                 SW                                 7.0                             9.0
                18:00                SSW                                 8.0                            10.0
                21:00                  S                                 9.0                            11.0
                00:00                  S                                12.0                            15.0

                                    Generated forecast
             Wind10M: W 8–13 backing SW by mid afternoon and S 10–15 by midnight.
             Wind50M: W 10–15 backing SW by mid afternoon and S 13–18 by midnight.

    Table 2.1: Weather data produced by the Numerical Weather Prediction model for 12 June
    2002 and the corresponding wind forecast text generated by SUMTIME-MOUSAM (Sripada
    et al., 2004). The full dataset includes approximately 40 weather parameters predicted for 72
    hours; only the wind speed and direction parameters used to generate the wind forecast fields are
    shown for brevity. Wind direction abbreviations follow the standard 16-point compass (e.g., SSW
    denotes south-southwest).

2.1. DATA - TO -T EXT G ENERATION                                                                                 27

forecasters, including corpus analysis and think-aloud sessions (Sripada et al., 2004). These rules
drive the decisions at each stage. Forecasters change the output through an external control-data
source rather than through the system code. Weathernews UK deployed the system operationally
and configured three control-data profiles, fine, default, and coarse, which give end users forecasts
at different levels of detail (Sripada et al., 2004).
     In the document planning stage, a bottom-up segmentation algorithm groups adjacent readings
into segments and derives a representative speed range for each segment; for example, in the
Wind10M forecast in Table 2.1, it summarises the wind direction readings at 06:00–09:00 as W 8–
13, because forecasters report operationally meaningful trends rather than individual data points.
The algorithm also identifies the wind direction changes that are significant enough to mention. In
this case, it selects the initial state (W 8–13), the shift to SW by mid-afternoon, and the further
change to S 10–15 by midnight.
     In the microplanning stage, corpus-derived rules map these content elements to words. These
include rules for selecting change verbs, such as “backing” for the directional shift from W to S in
Table 2.1, and rules for mapping time steps to time expressions such as “by mid afternoon”, “by
midnight” (Sripada et al., 2002). These deterministic rules address a practical problem revealed
by the corpus analysis: individual forecasters used language inconsistently. For example, some
used “in the evening” to mean 18:00, whereas others used it to mean 21:00, which could confuse
end users (Sripada et al., 2004).
     The realisation stage produces text that conforms to the marine-forecast sublanguage, in which
constructions such as ‘W 8–13 backing SW’ omit standard grammatical elements like inflected
verbs, because offshore workers are trained to read this compressed format (Reiter, 2025). The
system was operationally deployed to produce 150 draft forecasts per day, and end users preferred
its texts to human-written forecasts, largely because its consistent language reduced the ambiguity
caused by variation across forecasters (Sripada et al., 2004).
Winter road maintenance application. Turner et al. (2008b) developed a content-selection ap-
proach for the RoadSafe project, which generated textual summaries of weather prediction data to
help local councils decide when to apply salt and grit to roads. Like SumTime (Sripada et al., 2004),
Turner et al. (2008b) grounded RoadSafe in a parallel data-text corpus built from road ice weather
forecasts that meteorologists wrote as part of routine operations, paired with the corresponding nu-
merical weather prediction (NWP) data (Turner et al., 2008a,b). Analysis of the spatial descriptions
in this corpus showed that experts prefer certain frames of reference for certain parameters; for
example, they describe road surface temperature events using population (urban/rural), but describe
precipitation changes using altitude (Turner et al., 2008a).
     SumTime (Sripada et al., 2004) processed a one-dimensional time series for a single geo-
graphic location. By contrast, RoadSafe’s underlying GRIP2 model processed predictions for nine
meteorological parameters across several thousand geographic points every 20 minutes. At each
20-minute interval, the model produced a spatial snapshot of numerical values, such as road surface
temperature and wind speed, and the resulting sequence of snapshots was analogous to a video.
Turner et al. (2008b) based their approach on structural and semantic analysis techniques from
video processing.
   2 Geographical Road Ice Predictor model, developed in collaboration with Aerospace and Marine International.

2.1. DATA - TO -T EXT G ENERATION                                                                    28

     In the data analysis stage (corresponding to the signal analysis and data interpretation stages
in Figure 2.2), Turner et al. adapted three video-processing techniques to extract events from the
data. Spatial segmentation sorts grid points into coherent regions, event detection identifies when
conditions in those regions change, and keyframe extraction selects representative timestamps for
each detected change, such as which road surface temperature first drops below zero (Turner et al.,
2008b). These methods, however do not explain what the raw numbers mean in meteorological
terms or how to express event locations in forms useful to human readers. The remaining pipeline
stages address this:

    • A data analysis module addresses the first problem by grounding qualitative concepts, for
      example, determining whether a wind speed is “rising” or a road surface temperature is
      “falling”.

    • An additional spatial reasoner module computes the spatial relationships between events
      and geographic features, for example, determining that wind speed “rises on high ground”
      (Turner et al., 2008b).

    • The document planning stage then maps each event to an abstract event description containing
      the event type, location, and time.

    • The microplanning stage converts these descriptions into syntactic structures, selecting spatial
      phrases based on the frame of reference with the highest density, and the realisation stage
      produces the final output text (Turner et al., 2008b).

     Figure 2.3 shows how the document planning stage produces an abstract event description and
how the microplanning and realisation stages transform it into the final output text.


    Abstract event description (document planning output):
    {Event: {Parameter: road surface temperature, Type: decrease, Threshold:
    subzero},
    Location: {Density: 0.014, Relation: inside, Container: southwest},
    Time: 07:20}

     Realised text:
    ‘Road surface temperature will become subzero on high ground in the south west by early
     morning.’

     Figure 2.3: RoadSafe pipeline example: an abstract event description produced by the document
     planning stage and the corresponding natural language output, reproduced from Turner et al.
     (2008b).



Significance of BabyTalk. The BabyTalk family (Portet et al., 2009; Hunter et al., 2012; Mahamood
and Reiter, 2011), whose pipeline architecture is illustrated in Figure 2.1, is the most complex
of these rule-based data-to-text systems. BT-45 was evaluated offline using historical data from
a neonatal intensive care unit, BT-Nurse was evaluated in operational use in a neonatal unit, and
BT-Family was deployed and used for several years. However, building BabyTalk required over

2.1. DATA - TO -T EXT G ENERATION                                                                        29

one hundred expert rules for data interpretation alone, illustrating the scalability challenge inherent
in rule-based approaches.
Safe driving behaviour report. Another system that adopted the NLG pipeline architecture is
SaferDrive (Braun et al., 2018), a behaviour-change support system that generates personalised
weekly driving-feedback reports from telematic data, including GPS position and acceleration
signals collected via a smartphone application. Its signal analysis stage detects events such as
speeding, harsh braking, and harsh acceleration. The data interpretation stage clusters these events
(also called violations) and assigns importance values to messages, after which document planning
organises positive, negative, and violation-related feedback. Microplanning and realisation produce
the textual feedback intended to encourage safer driving behaviour. An evaluation with real
drivers showed that participants who received textual feedback improved their driving behaviour,
particularly with respect to speeding.
     Traditional NLG systems also use template-based generation (Reiter, 2025). These systems
fill in data directly into ready-made sentence structures in a single step (bypassing the five pipeline
stages). The simplest templates are mail-merge patterns. More expressive scripting frameworks
add conditional logic and basic computations, making them more flexible. A simple example is
shown below:

      Data values:
      teamA.name: Celtics, teamB.name: Bulls, teamA.score: 102, teamB.score: 96
      Template:
      The [teamA.name] defeated the [teamB.name] [teamA.score]–[teamB.score].
      Output:
      The Celtics defeated the Bulls 102–96.

     Gatti et al. (2018) applied template-based approach to generate multilingual football match
reports by populating templates with structured data from Wikidata. Sitompul et al. (2021) used
similar templates to verbalise laboratory test results by filling predefined sentence patterns with lab
values and qualitative interpretations. In both systems, the template explicitly encodes the mapping
between input variables and textual expressions.
     Template-based approaches provide developers with direct control over the output and are
effective when the schema remains stable and textual variation is limited. However, as domain
complexity increases, maintaining such systems becomes challenging; developers must create
additional templates to handle new lexical variants and facts introduced into the output.
     While rule-based NLG systems, including template-based approaches, offer strong controlla-
bility and transparency, large-scale systems may require thousands of rules, making them expensive
and time-consuming to build and maintain (Reiter, 2025). From a knowledge engineering perspec-
tive, developers must conduct knowledge acquisition studies (Sripada et al., 2002; Turner et al.,
2008a), encode the resulting expert knowledge as domain-specific rules, and maintain those rules as
the domain and user needs evolve. These limitations motivated researchers to explore data-driven
approaches that learn generation decisions from text corpora of aligned input–output3 pairs (Gatt
and Krahmer, 2018), rather than relying solely on handcrafted rules.
  3 In a training corpus, the output side of each input–output pair is a human-written reference text.

2.1. DATA - TO -T EXT G ENERATION                                                                30

2.1.3    Statistical and Hybrid Approaches
Early data-driven NLG approaches used statistical models to estimate probabilities over generation
decisions from aligned datasets of structured inputs and reference texts. This approach addressed
the knowledge-engineering bottleneck by reducing the need for many handcrafted rules. Within this
paradigm, some systems were primarily statistical, learning generation decisions directly from data,
while others were hybrid approaches that combined probabilistic modelling with explicit rule-based
components such as grammars, templates, or content selection rules, as summarised below.
Overgenerate-and-rank. In one of the earliest examples of this approach, Langkilde and Knight
(1998) introduced Nitrogen, a surface realisation system that used the overgenerate-and-rank
paradigm. The aim was to avoid hand-crafted rules for choosing between alternative phrasings. A
broad rule-based grammar generated every grammatical sentence for an input meaning representa-
tion, and stored them compactly as a word lattice. These candidates were ranked using an n-gram
language model, specifically a corpus-trained bigram language model.
n-gram . An n-gram is a sequence of n words; a 2-word sequence is a bigram and a 3-word
sequence is a trigram. A language model assigns a probability distribution over possible next-word
sequences (Jurafsky and Martin, 2014). By the chain rule of probability, the joint probability of
a sequence equals the product of the conditional probability of each word given all the previous
words:                                         n
                                   P(w1:n ) = ∏ P(wk | w1:k−1 )
                                              k=1

Estimating each conditional probability from the full preceding history is impractical because
language is creative: new sentences are invented all the time, and any particular context might
have never occurred in a corpus before (Jurafsky and Martin, 2014). The intuition of the n-gram
language model is to approximate the full history with just the last n − 1 words, an approximation
known as the Markov assumption:

                              P(wn | w1:n−1 ) ≈ P(wn | wn−N+1:n−1 )

     A bigram language model (n = 2), for example, conditions each word on only the immediately
preceding word: P(wn | wn−1 ).
     In the Nitrogen system, this bigram language model ranked all candidate sentences by their se-
quence probability and selected the highest-scoring (most fluent) output. This system demonstrated
a hybrid approach: rule-based symbolic grammar generated candidates, while a corpus-based
statistical model selected the most fluent output. Walker et al. (2001) extended this paradigm to
sentence planning in the SPoT system, where a simple sentence-plan generator produced multiple
alternative sentence plans for a given text plan, and a trainable ranker, trained on ratings from
human judges, selected the highest-rated plan. This approach avoided the hand-written rules used
by earlier sentence planners, which were difficult to scale and adapt to new applications.
Hybrid probabilistic generation. Belz (2007) developed pCRU, a hybrid probabilistic generation
framework that combined symbolic generation rules with a probability distribution over those
rules learned from an unannotated corpus. This allowed the framework to handle the variation
in generation decisions that purely rule-based systems fail to capture. Existing approaches came

2.1. DATA - TO -T EXT G ENERATION                                                                                  31

with their own problems: (i) statistical NLG was expensive and did not achieve reliable quality, (ii)
handcrafted pipelines required substantial development time and offered limited reusability. pCRU
addressed both by estimating rule probabilities directly from corpus data, so probabilistic choice
guided generation as it proceeded rather than as a post-hoc reranking step over fully generated
candidates, in contrast to the overgenerate-and-rank approaches (Langkilde and Knight, 1998;
Langkilde, 2002).
      In experiments using the SumTime weather forecast corpus (Sripada et al., 2002), pCRU
forecasts received language-quality ratings comparable to those of a handcrafted SumTime-Hybrid
NLG system. Across two studies where human judges rated forecasts, the combined evidence
showed pCRU forecasts were rated higher than those written by expert forecasters. Belz (2007)
attributed this to combining the linguistic accuracy of rule-based generation with the robustness of
corpus-derived probabilities.
Hybrid statistical template ranking. Kondadadi et al. (2013) combined template-based gener-
ation with statistical modelling, proposing a hybrid NLG system that ranked a bank of templates
automatically derived from a corpus using a statistical model based on edit-distance similarity and
corpus-derived features, so that document planning, microplanning, and surface realisation were
handled jointly by selecting optimal templates. They argued that this hybrid approach reduced
development cost compared to rule-based pipelines, and avoided errors propagating across these
stages.

Purely Statistical Approaches
In contrast to these hybrid systems, other work introduced models that used purely statistical
approaches to make generation decisions. Liang et al. (2009) introduced a probabilistic generative
model for learning correspondences between database records (input) and segments of output text,
addressing grounded language acquisition rather than text generation directly. The motivation was
to reduce the amount of training-data supervision required: prior work in learning semantics had
focused on aligned sentence-meaning pairs as training data, which are costly to obtain. Rather
than requiring such pairs, the model jointly resolves text segmentation, fact identification4 , and the
alignment between utterances and these facts. The model has a hierarchical structure over records,
fields within records, and lexical realisation used to describe them, with parameters learned using
the Expectation Maximisation algorithm (Dempster et al., 1977). Liang et al. (2009) evaluated the
model on text-to-record alignment across three domains: Robocup sportscasting, weather forecasts,
and NFL recaps, where it improved on previous supervised alignment approaches.
      Angeli et al. (2010) extended the model of Liang et al. (2009) into a text generation system.
They proposed a domain-independent probabilistic approach and unified handling of content
selection and surface realisation, which are traditionally separated in existing NLG systems. The
system decomposed generation into local decisions: record selection, field selection, and template
choice. A log-linear classifier assigned weights to each decision based on weights learned from
training data, and the system was comparable to state-of-the-art domain-specific systems on
Robocup, SumTime weather forecasts, and WeatherGov.

    4 Facts are the meaning representations of the utterances, derived from the records each utterance refers to (Liang

et al., 2009).

2.1. DATA - TO -T EXT G ENERATION                                                                                  32

Statistical lexical choice. While the statistical approaches discussed so far operated at the level of
records, content plans, or templates, Smiley et al. (2016) applied the same data-driven principle
to verb selection in data-to-text NLG. They claimed that percentage changes better register the
magnitude of change than absolute numbers, since the same absolute number can be large or small
depending on context: a $3 rise is only 0.01% in a $30,000 car but 100% in $3 gas. Their verb
generator chose verbs that express both the direction and intensity of percentage changes, such as
nudge up for small increases and skyrocket for large ones. The selection algorithm matched verbs
to the magnitude of change by computing the interquartile range of percentage changes associated
with each verb in a 14 million-article Reuters news corpus. The system’s verbs significantly
outperformed a random baseline.
Knowledge-light statistical generation. Mahapatra et al. (2016) presented a knowledge-light
framework for generating text from non-textual tabular data, to reduce the manual feature engineer-
ing effort of earlier statistical methods. Using a parallel corpus of wind-speed forecast data (Belz
and Kow, 2009) derived from the SumTime project (Sripada et al., 2002), their approach generated
fluent text from weather-forecast tables through attribute ordering, probabilistic content selection,
word-group insertion, and an n-gram language model.
      However, statistical and hybrid approaches5 still required extensive feature engineering and
domain-specific alignments between structured inputs and textual outputs (Gatt and Krahmer, 2018).
Many models relied on manually designed features or templates to represent generation decisions,
which limited their ability to generalise across domains. Subsequent advances in deep learning
and the availability of larger datasets have enabled neural models that learn representations and
generation behaviour directly from data, as discussed in Section 2.1.4.

2.1.4     Neural Language Models
Neural language models learn distributed representations and next-token probabilities directly from
data, mitigating the curse of dimensionality that limits count-based n-gram models when modelling
sequences over large vocabularies (Bengio et al., 2003). This section reviews the architectural
progression of these models, from the early feedforward network (Bengio et al., 2003) through
recurrent neural networks (including LSTM variants) (Mikolov et al., 2010; Sundermeyer et al.,
2012) to attention-based architectures (Bahdanau et al., 2014), and the Transformer architecture
(Vaswani et al., 2017). It then discusses the pre-trained language models, fine-tuning, and prompting
approaches alongside notable neural data-to-text systems.

Early Neural Language Model
Bengio et al. (2003) proposed a feedforward network that predicts the next word from a fixed-length
context window of previous words, using the same chain rule and Markov approximation discussed
in Section 2.1.3. Unlike the traditional n-gram language models, the model learns distributed
word representations and jointly learns the conditional probability function using a neural network
rather than smoothed count-based estimates (e.g., trigram). The model decomposes the conditional
probability as:
                                                            (︁                          )︁
                             f (i, wt−1 , . . . , wt−n ) = g i,C(wt−1 ), . . . ,C(wt−n ) ,

    5 In Section 2.1.4, the term ‘hybrid’ more commonly refers to systems that combine neural models with rule-based or

statistical components, rather than to the statistical-rule-based hybrid systems discussed in Section 2.1.3.

2.1. DATA - TO -T EXT G ENERATION                                                                                   33

where C(·) maps each word to a learned distributed feature vector (commonly known as word
embedding as discussed in the subsequent section), and g(·) is a feedforward neural network with
one hidden layer (using a tanh activation) and a softmax output over the vocabulary. Such networks,
generally with one or more hidden layers, are known as multi-layer perceptrons (MLPs) (Rumelhart
et al., 1985). The non-linearity is what distinguishes MLPs from the linear models of Section 2.1.3,
and, given sufficient hidden units, allows MLPs to approximate any continuous function (Hornik
et al., 1989). Both C and g are learned jointly during training 6 .
      Since g is smooth, small differences in features induce only small differences in the predicted
probability. Because semantically and syntactically similar words share similar feature vectors, this
enables the model to share parameters across related contexts and generalise to word combinations
that did not co-occur in training. For example, after seeing only “the cat is walking in the bedroom”
during training, the model could assign a reasonable probability to the unseen sentence “a dog was
running in a room” (Bengio et al., 2003). This mitigated the curse of dimensionality that limited
traditional n-gram models. However, the fixed-length context window restricted the model’s ability
to capture long-range dependencies.
Word embeddings. Subsequent work trained these representations on larger text corpora and
established the term word embeddings for these learned distributed feature vectors (Mikolov et al.,
2013a), replacing the sparse one-hot encoding used in earlier models.

              (a) One-hot encoding                                       (b) Dense word embedding
     V = {the, a, cat, dog, king, queen, is, walks}                  GloVe pre-trained, first 6 of 50 dimensions
             cat : (0, 0, 1, 0, 0, 0, 0, 0)                    cat : (+0.45, −0.50, −0.54, −0.02, +0.22, +0.55)
             dog : (0, 0, 0, 1, 0, 0, 0, 0)                    dog : (+0.11, −0.39, −0.58, −0.28, +0.71, +0.54)
             king : (0, 0, 0, 0, 1, 0, 0, 0)                   king : (+0.50, +0.69, −0.60, −0.02, +0.60, −0.13)
             queen : (0, 0, 0, 0, 0, 1, 0, 0)                  queen : (+0.38, +1.82, −1.26, −0.10, +0.36, +0.60)

                              (c) Cosine similarities over full 50 dimensions
                            Semantically related             Semantically unrelated
                            cos(cat, dog) = 0.92             cos(cat, king) = 0.39
                            cos(king, queen) = 0.78          cos(dog, queen) = 0.43

      Figure 2.4: One-hot versus dense word embedding representations for four example words.
      (a) One-hot encoding using an illustrative 8-word vocabulary; each word is assigned a unique
      dimension, and the vector length equals the vocabulary size. (b) Dense embedding using pre-
      trained GloVe (Wikipedia + Gigaword, 50 dimensions); only the first six dimension values are
      shown to illustrate that embeddings are real-valued vectors of fixed dimensionality. Individual
      values do not carry interpretable meaning on their own; semantic relationships are captured by
      the overall pattern across all 50 dimensions and quantified in panel c. (c) Cosine similarities,
      cos(a, b) = ∥a∥a·b∥b∥ , computed over the full 50-dimensional vectors. Semantically related pairs
      occupy closer positions in the embedding space than unrelated pairs.

      Figure 2.4 shows the differences between the two encodings. A one-hot encoding gives each
word a vocabulary-length vector with a 1 at the word’s index and 0s everywhere else. These vectors
are very high-dimensional, and every pair of distinct words is equally far apart, so they encode no
semantic relationship. A word embedding instead maps each word to a dense d-dimensional vector
    6 For brevity, we omit detailed discussion of the supporting components used to train neural networks: differen-

tiable non-linear activation functions (e.g., sigmoid, tanh, ReLU), loss functions, gradient-based optimisation, and the
backpropagation algorithm (Goodfellow et al., 2016).

2.1. DATA - TO -T EXT G ENERATION                                                                                34

(50–300 dimensions for the pre-trained word2vec and GloVe models discussed below). Related
words end up close together, so what the model learns about a frequent word carries over to related
words it has seen rarely or never (Goldberg, 2016). Two approaches became standard for learning
embeddings from large text corpora in an unsupervised7 way:

    • word2vec (Mikolov et al., 2013a): trained a shallow neural network8 to predict the context
       words around a target word (skip-gram) or the target word from its context (continuous
       bag-of-words). Words that appear in similar contexts therefore get similar vectors, which
       follows the distributional hypothesis that meaning can be inferred from context.

    • GloVe (Pennington et al., 2014): factorised a global word co-occurrence matrix (each entry
       counts how often two words appear together) into low-dimensional vectors. Where word2vec
       sees only a local context window, GloVe uses corpus-wide statistics.

     These embeddings have been shown to capture rich linguistic regularities, in particular exhibit-
ing linear structure in the vector space. For example, vector arithmetic over learned embeddings
yields analogies such as king − man + woman ≈ queen (Mikolov et al., 2013b). Word embeddings
became the standard input representations in subsequent neural language models.
Recurrent Neural Network (RNN) and Long Short-Term Memory (LSTM)
To address the fixed-context limitation, Mikolov et al. (2010) used a simple recurrent neural network
or Elman network (Elman, 1990) for language modelling, presenting the recurrent neural network
language model (RNN LM). At each time step t, the network forms an input x(t) by concatenating a
one-hot (1-of-N) encoding of the current word w(t) with its previous hidden state s(t − 1), updates
the hidden state, and produces a next-word distribution:
                                                        (︄          )︄                  (︄                  )︄
         x(t) = w(t) + s(t − 1),          s j (t) = f    ∑ xi (t) u ji ,     yk (t) = g    ∑ s j (t) vk j
                                                             i                               j


     where “+” denotes concatenation (following Mikolov et al. (2010)’s notation); the indices
i, j, and k range over the dimensions of the input vector, hidden state, and output vocabulary
respectively; u ji and vk j are learned weights; f is the sigmoid activation; and g is the softmax.
s j (t) is the j-th element of the hidden state s(t), and yk (t) is the k-th element of the output vector,
representing the probability that the next word is word k, given the previous word w(t) and the
context (or previous hidden state) s(t − 1); the softmax ensures y(t) is a valid distribution over the
vocabulary. Because the hidden state is updated recursively at every step, s(t) can encode contexts
of arbitrary length. This removes the fixed-length context window of the earlier feedforward models.
After training a character-level RNN on Wikipedia and other large corpora, Sutskever et al. (2011)
showed that it could generate text with a rich vocabulary, grammatical structure, and balanced
parentheses across long contexts.
     However, training RNNs with backpropagation through time suffers from the vanishing
gradient problem, identified earlier by Bengio et al. (1994): gradient signals attenuate exponentially
over long sequences, so the model fails to learn long-range dependencies. The Long Short-Term
   7Unsupervised methods learn from raw data without manual labels; supervised methods require labelled input-output

pairs.
   8A shallow neural network has a single hidden layer, whereas deep networks have multiple hidden layers.

2.1. DATA - TO -T EXT G ENERATION                                                                    35

Memory (LSTM) architecture (Hochreiter and Schmidhuber, 1997) was developed in the 1990s as
a recurrent neural network architecture specifically designed to address this problem. It replaces
the simple recurrent update with a gated memory cell, allowing gradient information to flow over
hundreds of time steps. Mikolov et al. (2010)’s RNN LM used the simple Elman network and
consequently inherited the vanishing-gradient limitation. Therefore, Sundermeyer et al. (2012)
adopted the LSTM architecture, demonstrating that LSTM-based language models outperformed
feedforward and standard RNN LMs on perplexity benchmarks for speech recognition language
modelling.
     Cho et al. (2014b) introduced the Gated Recurrent Unit (GRU), which simplifies the LSTM by
using two gates (reset and update) instead of three, achieving comparable performance with fewer
parameters and lower computational cost (Chung et al., 2014). Both LSTMs and GRUs became the
standard recurrent architectures for language modelling at that time. However, RNN architectures
process tokens sequentially, which limits parallelism during training and inference.

Sequence-to-Sequence (Encoder-Decoder Framework)
While RNN and LSTM language models predict one token at a time from a single recurrent state,
many text generation tasks, including data-to-text, require the model to map an entire input sequence
(or structured input) to an output sequence. Sutskever et al. (2014) formalised this setting with the
sequence-to-sequence (seq2seq) framework using two LSTMs. The encoder LSTM reads the input
sequence and produces a fixed-dimensional vector representation v, given by its last hidden state.
The decoder LSTM then generates the output sequence using a standard LSTM language model
formulation, with its initial hidden state set to v:

                                                                   T′
                       P( y1 , . . . , yT ′ | x1 , . . . , xT ) = ∏ P(yt | v, y1 , . . . , yt−1 )
                                                                  t=1
                          ⏞ ⏟⏟ ⏞ ⏞ ⏟⏟ ⏞
                          output sequence input sequence


Each output sequence ends with a special end-of-sentence token (<EOS>); the model stops gener-
ating when it produces <EOS>, which enables the framework to define a distribution over output
sequences of any length. The fixed-dimensional vector v creates a representational bottleneck: as
the input grows, more information must be compressed into the same vector, degrading performance
on long sequences (Cho et al., 2014a).

Soft Attention Mechanism for Neural Machine Translation (Alignment Model)
Bahdanau et al. (2014) introduced the attention mechanism to address the fixed-length bottleneck
of the basic encoder-decoder model on the English-to-French translation task. Rather than encoding
the entire source sentence into a single fixed-length vector, their proposed model, RNNsearch,
performs a (soft-)search over the input words (over a sequence of annotations computed by the
encoder), when generating each target word. The encoder is implemented as a bidirectional RNN
that maps the source sentence to annotations (h1 , . . . , hTx ); each hi contains information about the
complete input sequence with a strong focus on the context surrounding the i-th source word. The
decoder defines each output probability as:

                                                                                      Tx
                      P(yi | y1 , . . . , yi−1 , x) = g(yi−1 , si , ci ),     ci = ∑ αi j h j ,
                                                                                     j=1

2.1. DATA - TO -T EXT G ENERATION                                                                      36




     Figure 2.5: Sample attention alignment heatmap for English-to-French translation from
     Bahdanau et al. (2014). Rows correspond to English source words and columns to French target
     words. Each pixel shows the attention weight. Dark cells indicate higher attention weights. The
     example shows how the model learns soft alignments between the source and target words, and the
     non-monotonic reordering between the English phrase European Economic Area and its French
     translation zone économique européenne, where the English adjective-noun order is reversed in
     French.



where si is the decoder hidden state, and ci is a distinct context vector for each target word yi ,
computed as a weighted sum of the annotations. The attention weights αi j are computed by
a softmax over alignment scores produced by a feedforward neural network, referred to as the
alignment model.
     Figure 2.5 visualises the annotation weights by showing which source positions the model
considers more important at each decoding step. The joint learning of alignment and translation
produced substantial improvements over the basic encoder-decoder, especially on long sentences.
Bahdanau et al. (2014) acknowledged that handling unknown or rare words remained difficult.
The attention mechanism became a standard component of end-to-end neural NLG. The attention-
augmented RNN encoder-decoders evaluated in the E2E NLG challenge (Novikova et al., 2017), a
data-to-text benchmark in which systems generate natural language restaurant descriptions from
structured meaning representations, were built on the attention mechanism. However, the encoder

2.1. DATA - TO -T EXT G ENERATION                                                                            37

and decoder still relied on sequential RNN updates and could not be parallelised across the input
sequence.
Subword tokenisation. The poor handling of unknown and rare words (as mentioned above) arises
from operating with a fixed word-level vocabulary (Sennrich et al., 2016). Early models used word-
level tokenisation (Bengio et al., 2003; Mikolov et al., 2010), which requires very large vocabularies
and replaces unseen words with a special <UNK> token. Sutskever et al. (2011)’s character-level
approach avoids this limitation but produces very long sequences. To address both limitations,
Sennrich et al. (2016) proposed subword tokenisation9 using byte-pair encoding (BPE). Starting
from individual characters, BPE iteratively merges the most frequent adjacent pairs until a target
vocabulary size is reached, decomposing rare or out-of-vocabulary words into known subwords.
BPE produces a compact vocabulary of variable-length subword units that supports open-vocabulary
translation. Sennrich et al. (2016) showed that this approach outperformed back-off translation
baselines on machine translation tasks (English-to-German and English-to-Russian).

Transformer
RNN-based encoder-decoder models process sequences step by step: the hidden state ht depends on
the previous hidden state ht−1 and the current input xt , so computation must proceed one position
at a time. This sequential processing limits parallelisation within each training example. Long
sequences also increase memory usage, which can restrict the number of examples that can be
processed together in a batch (Vaswani et al., 2017). To overcome this limitation, Vaswani et al.
(2017) proposed the Transformer, an encoder-decoder architecture that replaces recurrence with
self-attention. In self-attention, each position in a sequence can attend directly to every other
position, allowing relationships across the sequence to be computed in parallel rather than carried
forward step by step through recurrent hidden states. This mechanism is important for complex data-
to-text because the model must consider how different rows and fields interact before deciding what
information to include and how to verbalise it. Figure 2.6 shows an overview of this architecture
for the machine translation task, adapted from Tunstall et al. (2022).


        Transformers                   FFNN          State 1                     FFNN       Transformer

               are                     FFNN          State 2                     FFNN        sind


              great                    FFNN          State 3                     FFNN       grossartig


                     !   Attention     FFNN          State 4      Attention      FFNN        !


                               Encoder block                           Decoder block



     Figure 2.6: Schematic overview of the encoder-decoder architecture of the original Trans-
     former (Vaswani et al., 2017), adapted from Tunstall et al. (2022). The encoder (blue) and
     decoder (red) each consist of 6 layers in which a self-attention mechanism operates on all token
     positions in the same layer simultaneously, followed by a feedforward neural network (FF NN).
     Input tokens (left) are mapped through the encoder to intermediate states; the decoder attends to
     these states to produce output tokens (right).

   9Variants such as WordPiece (used in BERT (Devlin et al., 2019)) and SentencePiece (used in T5 (Raffel et al.,

2020)) became standard in Transformer-based language models.

2.1. DATA - TO -T EXT G ENERATION                                                                   38

     Vaswani et al. (2017) described an attention mechanism as mapping a query and a set of
key–value pairs to an output representation. The output is computed as a weighted sum of the
values, where the weight assigned to each value is determined by a compatibility function between
the query and the corresponding key. The Transformer uses a specific compatibility function called
scaled dot-product attention:

                                                                           QK ⊤
                                                                      (︃        )︃
                                 Attention(Q, K,V ) = softmax              √       V,
                                                                            dk
     where Q, K, and V are query, key, and value matrices obtained from learned linear projections
                                                                            √
of the input representations; dk is the dimensionality of the keys; and the dk scaling prevents
large dot-product magnitudes, which would otherwise push the softmax function into regions with
very small gradients (Vaswani et al., 2017). Rather than applying this function in isolation, the
Transformer uses multi-head attention, which performs the scaled dot-product attention h times
in parallel, where h is the number of attention heads10 (set to h = 8 in the original Transformer).
The h heads use different learned projections of Q, K, and V , and their outputs are concatenated.
Multi-head attention is the mechanism used throughout the encoder and decoder layers, allowing the
model to attend to information from different representation subspaces simultaneously. Subsequent
analysis has shown that individual heads can specialise in specific linguistic patterns, such as
syntactic dependencies and coreference relations (Clark et al., 2019).
     In the decoder, future positions are masked during self-attention so that each token can attend
only to previously generated tokens, preserving the autoregressive generation process (Vaswani
et al., 2017). Because recurrence has been removed, positional encodings are added to the input
embeddings to preserve information about token order. This architecture substantially improved
both translation quality and training efficiency on the WMT 2014 English-to-German task; the
Transformer achieved 28.4 BLEU11 , more than 2 BLEU points above the previous state-of-the-art,
while requiring far less training time (3.5 days on 8 GPUs) (Vaswani et al., 2017).

Pretrained Language Models
The original Transformer was trained from scratch on a large parallel corpus for machine translation
(Vaswani et al., 2017). This architecture made sequence modelling far more efficient, but training a
transformer from scratch still required a large task-specific corpus. This is a constraint for data-to-
text, where labelled input-output pairs are not always available (Li et al., 2024b). This motivated
the development of transfer learning (Tunstall et al., 2022): rather than learning a task from scratch,
a model is first pretrained on large unlabelled corpora using a self-supervised objective, such as
next-word prediction, to learn general linguistic patterns without manual labels.
     After pretraining on a general corpus such as Wikipedia, the model can go through an optional
domain adaptation step: continued pretraining on in-domain text such as IMDb movie reviews,
using the same language modelling objective. The model is then fine-tuned on a downstream task
using a labelled task-specific dataset, for example, sentiment classification of those movie reviews
(Tunstall et al., 2022). ULMFiT, the three-stage paradigm introduced by Howard and Ruder (2018)
for LSTM-based language models, achieved substantial gains over earlier transfer learning methods
  10 This h is distinct from the RNN hidden state vector h mentioned earlier.
                                                          t
  11Automatic metric scores are discussed in detail in Section 2.3.1

2.1. DATA - TO -T EXT G ENERATION                                                                               39

on six text classification benchmarks. This pretraining-then-fine-tuning paradigm, optionally with
an intermediate domain-adaptation step, now underpins the Transformer-based pretrained language
models discussed below.
     These pretrained language models broadly fall into two architectural families:

    • Encoder-decoder language models such as T5 (Raffel et al., 2020) and BART (Lewis et al.,
       2020) explicitly model the conditional probability P(y | x) with separate encoder and decoder
       stacks, and have been widely adapted for data-to-text via task-specific fine-tuning (Kale
       and Rastogi, 2020). To reduce the computational cost of pretraining encoder-decoders from
       scratch, Rothe et al. (2020) showed that a pretrained encoder (e.g., B ERT (Devlin et al.,
       2019)) and a pretrained decoder (e.g., G PT-2 (Radford et al., 2019)) can be combined to
       form effective sequence-to-sequence models for news summarisation and machine translation
       tasks12 .

    • Decoder-only (autoregressive) language models include the GPT family (Brown et al., 2020),
       B LOOM (Workshop et al., 2022), L LAMA (Touvron et al., 2023), M ISTRAL (Jiang et al.,
       2024), Anthropic’s C LAUDE family (Anthropic, 2024), and Q WEN (Qwen et al., 2025).
       Unlike encoder-decoder models, they have no separate encoder: x and y are concatenated into
       one causal token sequence, and the joint distribution is factorised autoregressively (Radford
       et al., 2018). The conditional P(y | x) is therefore learned by ordinary next-token prediction
       over the concatenated sequence (Radford et al., 2019). At inference time, decoder-only
       language models receive the task instructions and the input data as part of a single prompt,
       and generate the output as a completion of that prompt (Brown et al., 2020). In the last
       five years, decoder-only LLMs have been further aligned with human preferences through
       reinforcement learning from human feedback (RLHF), in which a reward model trained on
       human preference comparisons is used to fine-tune the language model (Ouyang et al., 2022).
       From 2024 onwards, decoder-only LLMs support context windows of hundreds of thousands
       to over a million tokens (e.g., 128K tokens for L LAMA 3 (Grattafiori et al., 2024) and
       Q WEN 2.5 (Qwen et al., 2025), and up to 1M tokens for extended-context variants such as
       Q WEN 2.5-1M). This means an entire long structured input can be included in the prompt
       without aggressive truncation or serialisation.

Example Neural Systems
Lebret et al. (2016) adapted a feedforward conditional neural language model (Bengio et al., 2003)
to generate biographical sentences from fact tables (the WikiBio dataset of Wikipedia biographies),
introducing local and global table conditioning along with copy actions to handle out-of-vocabulary
tokens. Moving from single-sentence generation to longer-form generation, Wiseman et al. (2017a)
trained an attention-based RNN encoder-decoder with a copy mechanism on the RotoWire dataset of
basketball box-score data paired with multi-paragraph game summaries, showing that such models
find it difficult to produce long descriptions that remain faithful to the complex structured input.
Subsequent work attempted to improve faithfulness through complementary approaches.
   12 Encoder-only models such as B ERT (Devlin et al., 2019) and RO B ERTA (Liu et al., 2019) are not included here

as standalone generative models, since they are designed for representation learning and understanding tasks (e.g.,
classification and named entity recognition) rather than text generation.

2.2. DATASETS AND I NPUT C HARACTERISTICS /P ROPERTIES                                                                40

      Puduppully et al. (2019) trained an LSTM-based encoder-decoder on RotoWire that decom-
poses generation into the classical pipeline stages of content selection, content planning, and surface
realisation (Reiter and Dale, 2000): their model produces an explicit content plan (a sequence of
pointers to input records specifying which records to verbalise and in what order) before generating
the description with a decoder and copy mechanism conditioned on the plan.
      Parikh et al. (2020) constrained the task itself, introducing the ToTTo dataset, a controlled
table-to-text task in which the cells to be summarised are highlighted in the Wikipedia source table
and paired with a pre-existing one-sentence description from that Wikipedia page. This performs
the content selection step in advance, during the input pre-processing stage, so that only highlighted
cells need to be verbalised. However, the highlighted cells are not always complete, i.e., relevant
adjacent cells are missing and highlighted cell values are not always atomic, among other problems
studied in Chapters 4 and 5. Kale and Rastogi (2020) used pretrained Transformer language models
such as T5 fine-tuned on the ToTTo dataset.
      Kasner and Dušek (2022) avoided fine-tuning on noisy human-written references and pro-
posed a zero-shot pipeline of general-domain operations (ordering, aggregation, and paragraph
compression inspired by the pipeline approach) trained on a synthetic corpus WikiFluent based on
English Wikipedia, and evaluated on the WebNLG and E2E datasets. Because the pipeline is trained
on clean general-domain lexical operations rather than on natural language, the model does not
overfit to training-data noise and produces more semantically consistent output. Kasner and Dušek
(2024) analysed open LLMs (L LAMA 2, M ISTRAL, and Z EPHYR) on data-to-text generation and
collected new structured data records from public APIs instead of using standard benchmarks to
avoid training-data contamination (Balloccu et al., 2024). The outputs were fluent in the zero-shot
setting, but both human evaluation and a reference-free GPT metric showed that more than 80% of
the outputs contained at least one semantic error.
      None of the above approaches completely eliminated the factual errors in the output text,
and the automatic metrics (see Section 2.3.1) used to report these improvements do not reliably
measure factual accuracy. This thesis takes the input-side approach that improves factual accuracy
through input quality and structure rather than through architectural modifications to the generation
model (Chapters 5 and 6). Section 2.2 reviews input representations and datasets across data-to-
text in depth, and Section 2.3 reviews evaluation methodology. Chapter 3 then introduces the
specific evaluation framework adopted in this thesis, which relies primarily on human judgement,
complemented by automatic metrics and the LLM-as-a-judge framework applied in Section 6.713 .

2.2      Datasets and Input Characteristics/Properties
This section examines the input aspects of data-to-text generation. The structure and quality of
input data influence what neural systems can learn and how faithfully they can produce output text
conditioned on that data, also referred to as fidelity to data in Thomson et al. (2023).
      Section 2.2.1 describes three input factors that affect generation, and Section 2.2.2 reviews
important data-to-text datasets with particular attention to the datasets whose input characteristics
motivate the interventions developed in Chapters 5 and 6.
   13 Detailed reviews of recent neural data-to-text work specific to each contribution appear in the related work section

of each subsequent chapter.

2.2. DATASETS AND I NPUT C HARACTERISTICS /P ROPERTIES                                                           41

2.2.1      Why Input Quality, Complexity, and Structure Matter
Three properties of the input affect how accurately a neural system can generate text from it: its
quality, its complexity, and its structure.

Input Quality
The performance of a neural data-to-text system is constrained by the quality and structure of
its input. This intuition is the familiar garbage in, garbage out problem in machine learning:
when the input data or training references contain noise, omissions, or misalignments between
input and reference text, the system reproduces these problems as factual errors in its output14 .
Dušek et al. (2019) demonstrated the input problems for end-to-end neural NLG by cleaning the
E2E dataset (Novikova et al., 2017) and showing that the same models trained on the cleaner
data produced substantially more faithful output. A similar finding was reported by Wang (2019):
approximately 40% of the content in human-written summaries in RotoWire (Wiseman et al.,
2017a) is not grounded in the input box scores, and training on a purified version of the dataset,
RotoWire-FG (Fact Grounding), improved the data fidelity of state-of-the-art models at that time.
Together, these studies show that cleaner input-reference alignment in the training data improves
the factual accuracy of generated output (Dušek et al., 2019; Wang, 2019).

Input Complexity
The term ‘complex’ refers to inputs that are long and schema-rich, which require the model to
interpret information across many records and attributes to produce accurate summaries. In data-to-
text tasks, complexity varies according to the input type within the dataset and comes from a few
sources:

    • Feature-value pairs: The E2E dataset (Novikova et al., 2017) has fewer features (or
        attributes) with atomic values (e.g., name, eatType, familyFriendly) to describe a restaurant,
        while basketball box-score data is represented as nested JSON, with game-level metadata,
        team objects, and player-level statistics (Thomson et al., 2020a). Both are feature-value data,
        but the box score requires the model to analyse far more entities and to map each value to the
        correct entity.

    • Time-series data and amount of data processing: Among rule-based NLG systems, the
        SumTime system was built on SUMTIME-METEO (Sripada et al., 2002), a parallel corpus that
        pairs a small number of numeric weather parameters recorded over time with human-written
        forecasts, whereas the BabyTalk systems (Portet et al., 2009) go further, processing megabytes
        of noisy sensor data together with free-text clinical notes, which requires substantial data
        processing (also called signal analysis) before any text can be generated. Because the
        physiological data in BabyTalk is not publicly available, the NBA play-by-play data studied
        in this thesis (Chapter 6) offers a publicly available alternative with similar time-series data,
        where each record encodes a temporally ordered game event, and the neural model must
        reason over event sequences rather than independent records.
   14 Throughout this thesis, a factual error means output that is not faithful to the input. Whether unsupported new

information in the output is factually correct against world knowledge is out of scope; such content is annotated
NOT- CHECKABLE (see Chapter 3).

2.2. DATASETS AND I NPUT C HARACTERISTICS /P ROPERTIES                                               42

        While the play-by-play data may be less complex than the physiological data in BabyTalk, it
        still requires the model to track game events over time (such as field goals, rebounds, assists,
        blocks, and steals) and relate them to the players and teams involved by analysing over 450
        records per game.

    • Other complexity factors: Beyond the input type, complexity also comes from what the
        model must produce and compute:

           – Output length: Longer outputs require the model to select, order, and organise more
             input records into coherent multi-sentence or paragraph summaries. Producing factually
             accurate multi-paragraph summaries grounded in NBA box-score data (Puduppully
             et al., 2019; Thomson et al., 2023) or NBA play-by-play data (Sundararajan et al., 2025)
             is harder than producing single-sentence E2E restaurant descriptions (Novikova et al.,
             2017).
           – Arithmetic and numerical reasoning: Neural models struggle with numeric reasoning
             (Ji et al., 2023). The model may need to copy a number directly from the input or
             compute a sum, difference, or average before reporting it in the summary. Some
             examples include describing a rise or fall in a percentage, such as vote share or shooting
             percentage (Sundararajan et al., 2025), expressing a numerical value in words rather
             than digits, or identifying statistical alternatives, such as a double-double or triple-
             double, in basketball summaries (Thomson et al., 2023). This numeric reasoning adds
             another layer of complexity to the tasks studied in this thesis.

Input Structure
Input structure refers to the form in which the underlying data is presented to the model. A relational
table, a linearised sequence of field-value records, an RDF graph of subject–relation–object triples,
and a JSON encoding of nested attributes can all encode the same underlying data. The choice of
representation can affect faithfulness in the generated output. For example, Kawarada et al. (2024)
showed that Python-style formats, such as dictionaries, nested lists, and row-based representations,
outperformed natural language, HTML, and LaTeX formats for stock market comment generation
from numerical sequences. In contrast, Howcroft et al. (2024) compared attribute-value pairs
with RDF triples as inputs to fine-tuned seq2seq models and LLMs, and found that the choice of
representation had little effect on output quality. Neither study examined long inputs with hundreds
of records. Chapter 6 addresses this gap by comparing JSON, row-structured, and unstructured
representations of NBA play-by-play data, and their effect on factual errors in the generated game
summaries.
2.2.2     Input Representations in Data-to-Text Datasets
Having briefly discussed these input forms in Section 2.1.1, this section examines each input type
and structure in more detail, illustrated with examples. Table 2.2 summarises them, which range
from simple feature-value pairs to semi-structured data and charts.
Feature-value Pairs
In the E2E dataset (Novikova et al., 2017), each input is a set of slot-value pairs describing a single
restaurant, such as its name, food type, and price range, with the number of slots ranging from three

2.2. DATASETS AND I NPUT C HARACTERISTICS /P ROPERTIES                                                  43


   Input Type          Description                      Example Datasets
   Feature-value       Slot–value pairs; infobox        E2E (Novikova et al., 2017);
   pairs               fields and values                WikiBio (Lebret et al., 2016)
   RDF triples         Subject–predicate–object         WebNLG DBpedia triples (Gardent et al.,
                       triples encoding entities        2017b);
                       and relations                    RDF-to-text generation (Gao et al., 2021)
  Tabular inputs       Rows as entities and             ToTTo (Parikh et al., 2020);
  (includes time       columns as attributes;           SUMTIME-METEO (Sripada et al., 2002);
  series)              time-series data as rows of      BabyTalk (Portet et al., 2009)
                       time-stamped values, such
                       as sensor data
   Semi-structured     Nested records (NBA box- SportSett (Thomson et al., 2020a);
   data logs           score statistics grouped by Play-by-Play NBA logs (Sundararajan et al.,
                       team and player; temporally 2025)
                       ordered play-by-play event
                       logs)
   Charts              Chart images, or their un- Chart-to-text (Kantharaj et al., 2022)
                       derlying data tables (bar,
                       line, and pie charts)

     Table 2.2: Overview of common input types in data-to-text generation. Semi-structured data
     logs are more deeply nested than the other input types, and this nesting can be preserved or
     flattened when the data is given to a model; Chapter 6 compares row-structured (nesting
     flattened), JSON (nesting preserved), and unstructured representations of NBA play-by-play data.


to eight. Each input is paired with a short natural-language description, written by crowdworkers
who viewed pictures of the restaurant rather than the slot-value input pairs (Figure 2.7). As a result,
some descriptions include details not present in the input, resulting in input-reference misalignment.
Dušek et al. (2019) addressed this misalignment by cleaning the dataset (removing additional input
features and correcting the reference text) and showed that models trained on the cleaned data
produced more faithful output.
     Figure 2.8 shows an example from the WikiBio dataset (Lebret et al., 2016), which also uses
feature-value pairs from Wikipedia infoboxes (for example, name, birth date, occupation, and other
details), each paired with the opening sentence of the corresponding biography. It is also a noisy
dataset: extra information not present in the infobox appears in 62% of references (Dhingra et al.,
2019a). In both datasets, the input aligns closely with the output, so the main challenge is not
content selection but the quality of the input-reference alignment. Because models are fine-tuned
on these reference texts, the noise in the training data is reproduced as unsupported content in the
output.

RDF Triples
A knowledge graph encodes semantic relations between real-world entities as structured subject–
predicate–object triples (Schneider et al., 2022; Lango and Dusek, 2025). WebNLG (Gardent et al.,
2017b) is an English-language dataset designed as a benchmark for the microplanning stage in the
NLG pipeline (as discussed in Section 2.1.2). Each input is a set of one to seven DBpedia triples,

2.2. DATASETS AND I NPUT C HARACTERISTICS /P ROPERTIES                                                 44


     Input                              Reference text(s)
     name[Loch Fyne],                  Loch Fyne is a family-friendly restaurant providing
     eatType[restaurant],              wine and cheese at a low cost.
     food[French],                     Loch Fyne is a French family friendly restaurant
     priceRange[less than £20],        catering to a budget of below £20.
     familyFriendly[yes]

     Figure 2.7: An E2E sample (Novikova et al., 2017) with two of its reference texts. The first
     one mentions wine and cheese, details absent from the input, illustrating the input-reference
     misalignment in the dataset.


     Input (infobox)                                        Reference sentence
     Birth name: Michael Dahlquist                          Michael Dahlquist (22 December
     Born: December 22, 1965, Seattle, Washington           1965 – 14 July 2005) was a drum-
     Died: July 14, 2005 (aged 39), Skokie, Illinois        mer in the Seattle band Silkworm.
     Genres: Male,
     Occupation(s): Drummer
     Instruments: Drums

     Figure 2.8: A WikiBio training data sample (Lebret et al., 2016). The reference mentions
     the band Silkworm, which cannot be inferred from the infobox, illustrating the input-reference
     misalignment in the dataset (Dhingra et al., 2019a). The Genres: Male field, where the value is
     not a musical genre, illustrates the noise present in the input infoboxes.


taken from 15 entity categories and paired with crowdsourced reference texts. Later versions of the
WebNLG challenge extended the task to Russian language generation (Castro Ferreira et al., 2020).
Unlike the depth-one feature-value pairs in E2E and WikiBio (Gardent et al., 2017a), the triples
may share a subject, or the object of one triple may be the subject of another, so the input forms a
connected graph rather than a flat list. Figure 2.9 shows an example of aggregation, where three
facts about the same person are combined into a single output sentence.

     Input (RDF triples)                                    Reference text
     (John_E_Blaha, birthDate, 1942-08-26)                  John E Blaha, born in San Antonio
     (John_E_Blaha, birthPlace, San_Antonio)                on 1942-08-26, worked as a fighter
     (John_E_Blaha, occupation, Fighter_pilot)              pilot.

     Figure 2.9: A WebNLG sample (Gardent et al., 2017b). The three triples share the subject
     John_E_Blaha, which the system merges into a single sentence rather than repeating the name.


Tabular Inputs
Relational tables organise data into rows and columns, where rows typically correspond to entities
and columns to their attributes. In rule-based NLG systems for daily weather forecasts, each row
corresponds to a time step, while the columns specify attributes such as wind speed, wind direction,
and gust (Sripada et al., 2002). The ToTTo dataset (Parikh et al., 2020) is a widely used table-to-text
benchmark that draws its inputs from Wikipedia tables, which may include hierarchical headers
and merged cells. As shown in Figure 2.10, the input consists of a subset of cells from a single

2.2. DATASETS AND I NPUT C HARACTERISTICS /P ROPERTIES                                                                    45


 Input data from ToTTo (includes metadata such as Title, and highlighted cells in yellow):
 Table Title: Robert Craig (American football)
 Section Title: National Football League statistics
                                          RUSHING                                           RECEIVING
 YEAR        TEAM         ATT      YDS        AVG       LNG       TD        NO.       YDS        AVG       LNG       TD
 1983        SF           176      725        4.1       71        8         48        427        8.9       23        4
 1984        SF           155      649        4.2       28        4         71        675        9.5       64        3
 1985        SF           214      1050       4.9       62        9         92        1016       11        73        6
 1986        SF           204      830        4.1       25        7         81        624        7.7       48        0
 1987        SF           215      815        3.8       25        3         66        492        7.5       35        1
 1988        SF           310      1502       4.8       46        9         76        534        7.0       22        1
 1989        SF           271      1054       3.9       27        6         49        473        9.7       44        1
 1990        SF           141      439        3.1       26        1         25        201        8.0       31        0
 1991        RAI          162      590        3.6       15        1         17        136        8.0       20        0
 1992        MIN          105      416        4.0       21        4         22        164        7.5       22        0
 1993        MIN          38       119        3.1       11        1         19        169        8.9       31        1
 Totals      -            1991     8189       4.1       71        56        566       4911       8.7       73        17

 Output/Reference Text faithful to the above Input:
 Craig finished his eleven NFL seasons with 8,189 rushing yards and 566 receptions for 4,911 receiving
 yards.

      Figure 2.10: An example from the ToTTo dataset (Parikh et al., 2020) where generating the
      reference text requires numerical reasoning over the highlighted cells, such as counting the eleven
      seasons and selecting the correct rushing and receiving totals.


table (highlighted in yellow), paired with a relevant sentence from the same Wikipedia page as
the reference text (output). In this example, the statistics columns are grouped under the headers,
‘Rushing’ and ‘Receiving’15 . Each row corresponds to a single season, identified by the ‘Year’
column, with the ‘Team’ column showing the team Robert Craig played for that season. The task
requires not only copying the highlighted cell values correctly but also reasoning over them, such as
counting eleven seasons from the highlighted rows, to produce the reference text. This thesis studies
the Politics domain of ToTTo, analysing the factual errors in generated descriptions in Chapter 4
and addressing non-standard input problems in Chapter 5.

Semi-structured Data
Inputs may also take semi-structured forms, such as event logs or long time-series data from
simulations of physical systems (Portet et al., 2009), or document-style representations such as
XML, which serve as structured inputs in data mining and related data-processing tasks (Bitincka
et al., 2010). These are designed for automated storage, monitoring, and analysis rather than direct
human interpretation. Before generating text from such inputs, researchers often apply operations
such as filtering, aggregation, and comparison to synthesise these complex data sources and identify
  15 In American football, rushing refers to advancing the ball by running with it, and receiving to advancing it by catching

a forward pass. The two headers group parallel columns: a count of rushing attempts (ATT) or number of receptions
(NO.), followed by yards gained, average yards, longest gain, and touchdowns. Further definitions of football statistics are
given in the Pro-Football-Reference glossary, https://www.pro-football-reference.com/about/glossary.htm.

2.2. DATASETS AND I NPUT C HARACTERISTICS /P ROPERTIES                                                                       46

 Name               Starter     FG    FGA    FG%      3P    3PA    3P%      FT   FTA   FT%    REB   AST   STL   BLK   TOV   PTS
 Tobias Harris        Yes       10     17    0.588     3     6      0.5      1    2     0.5     5    4     5     1      0    24
 Nikola Vučević     Yes       10     18    0.556     0     0       -       5    5      1     14    3     0     0     1     25
 Victor Oladipo       Yes        3      5     0.6      1     1       1       4    5     0.8     6    3     0     1      4    11
 Evan Fournier        Yes        5     13    0.385     3      6     0.5      1     2    0.5     2     8    1     0      4    14
 Channing Frye        Yes        4      6    0.667     4      6    0.667     0     0     -      5     3    0     0      1    12
 Orlando Totals        -        41     79    0.519    13     26     0.5     12    15    0.8    39    33    9     2     11   107


       Figure 2.11: Orlando Magic partial player statistics and full team totals (Thomson et al.,
       2023).

 Name                 Starter    FG    FGA    FG%      3P    3PA    3P%     FT   FTA   FT%    REB   AST   STL   BLK   TOV   PTS
 Andre Drummond         Yes       5     12    0.417     0      0             2     4    0.5    10     0    0     3      2    12
 Caron Butler           No        5     11    0.455     3      5     0.6     7     7     1      6     1    0     0      0    20
 Detroit Totals          -       32     80     0.4     11     24    0.458   18    24   0.75    41    17    5     4     14    93


       Figure 2.12: Detroit Pistons partial player statistics and full team totals (Thomson et al.,
       2023).


the most salient information (Rebuffel et al., 2020).
       Wiseman et al. (2017a); Thomson et al. (2020a) represent basketball game statistics as records
of player and team data. Figure 2.11 and Figure 2.12 show these statistics in the tabular layout16
for readability, but the underlying data is stored in nested form: in the SportSett dataset17 , each
record combines game-level metadata with nested team objects containing line scores, team-level
attributes, and player-level statistics. To be given to a neural model, each record is linearised into a
sequence of key-value pairs, as sequence-to-sequence models require a flat input sequence rather
than a nested structure. Prompt-based LLMs do not require this explicit linearisation step, and
the box-score data for recent games used in Chapter 6 is passed to the model in row-structured or
JSON form within the prompt, the row-structured form flattening the records into rows and the
JSON preserving the nested structure.
       Similarly, NBA play-by-play logs (Sundararajan et al., 2025) provide another example of
semi-structured input, in which each record captures a temporally ordered in-game event, with
fields for the period, game clock, player names, play description, event type, action type, outcome,
current scores and cumulative scores. With potentially more than 450 records per game, these logs
highlight the granularity and sequential nature of play-by-play data (see Figure 2.13).
       Both data sources describe games played within the structure of the National Basketball
Association (NBA), which is organised into two conferences (Eastern and Western), each comprising
three divisions of five teams. These groupings can vary across seasons but are fixed within a season.
During the regular season, each team plays 41 games at its home stadium and 41 games “on the road”
as visitors to an opponent’s home, after which the conference standings determine which teams
advance to the playoffs. Games within a season are numbered sequentially, and seasons usually run
from late October to early April. This thesis uses NBA play-by-play data to study input structure
in Chapter 6 through human evaluation of the generated summaries, comparing row-structured,
JSON, and unstructured representations of the same game data. Section 6.7 of Chapter 6 then
examines how multiple LLM judges perform on summaries generated from box-score data and
from play-by-play data, and assesses their agreement with human annotation.

  16 This game is taken from https://www.basketball-reference.com/boxscores/201411170DET.html.
  17 https://huggingface.co/datasets/GEM/sportsett_basketball

2.3. E VALUATION OF DATA - TO -T EXT NLG S YSTEMS                                                                47

Time      Period    Team                 Primary Player       Secondary Player    Play Description
2:56.0    OT1       Los Angeles Lakers   Anthony Davis        N/A                 Anthony Davis makes free throw 1
                                                                                  of 2
2:56.0    OT1       Los Angeles Lakers   Anthony Davis        N/A                 Anthony Davis makes free throw 2
                                                                                  of 2
2:45.0    OT1       Atlanta Hawks        De’Andre Hunter      LeBron James        De’Andre Hunter misses 2-pt layup
                                                                                  from 10 ft (block by LeBron James)
2:44.0    OT1       Atlanta Hawks        N/A                  N/A                 Offensive rebound by Team
2:33.0    OT1       Atlanta Hawks        Trae Young           N/A                 Trae Young makes 2-pt layup from
                                                                                  2 ft
2:13.0    OT1       Los Angeles Lakers   LeBron James         N/A                 LeBron James makes 3-pt jump shot
                                                                                  from 25 ft

(a) Temporal information, Team and Player details, and Play description in row-structured input.

Event Type      Action Type   Outcome    Distance (ft)   Current Points Scored   LAL Cum. Score      ATL Cum. Score
Shot            Free Throw    Made       N/A             LAL: 1                  LAL: 123            ATL: 123
Shot            Free Throw    Made       N/A             LAL: 1                  LAL: 124            ATL: 123
Shot            Layup         Missed     10              No points scored        LAL: 124            ATL: 123
Rebound         Offensive     N/A        N/A             No points scored        LAL: 124            ATL: 123
Shot            Layup         Made       2               ATL: 2                  LAL: 124            ATL: 125
Shot            Jump Shot     Made       25              LAL: 3                  LAL: 127            ATL: 125

(b) Structured event and score details in row-structured input.

       Figure 2.13: Excerpt of row-structured play-by-play input representation (partial game).
       This is a single table split into upper and lower panels for readability. ‘N/A’ indicates that the
       attribute does not apply.


Chart-to-text
Kantharaj et al. (2022) introduced the chart-to-text benchmark, in which models generate textual
summaries of salient trends and comparisons from chart inputs. The benchmark defines two
problem variations that differ in what the model receives as input: in one, the model reads the
chart’s underlying data table, making the task a form of table-to-text generation; in the other, the
model receives only the chart image and must extract the data from it before generating the summary.
This differs from earlier work in clinical monitoring, where researchers compared graphical trends
and textual summaries as alternative outputs for the same underlying time-series data, rather than
using charts as inputs to the NLG system (Law et al., 2005; Gatt et al., 2009; Mahamood et al.,
2014).
       This thesis focuses on two input types: tabular inputs from ToTTo, and semi-structured NBA
play-by-play and box-score logs. Chart inputs are not studied, as they add a visual-perception step
(extracting the data from the image), whereas the focus here is faithfulness to the input.

2.3       Evaluation of Data-to-Text NLG Systems
Having discussed how NLG systems generate text in Section 2.1 and the different input charac-
teristics on which output summaries are based in Section 2.2, this section reviews approaches to
evaluating data-to-text output. An ideal evaluation should be both valid and reliable: it should
measure the intended property rather than a proxy, and produce consistent judgements across
annotators or on repeated runs (Chollet, 2019).
       Evaluation in NLG can be intrinsic or extrinsic. Intrinsic evaluation assesses properties of
the generated text itself, such as its fluency, grammaticality, and factual accuracy against the input.

2.3. E VALUATION OF DATA - TO -T EXT NLG S YSTEMS                                                    48

Extrinsic evaluation (or impact evaluation) measures the effect of the output on a downstream task
or user, for example whether it helps users make decisions more quickly or accurately. In practice,
extrinsic evaluation is rare in NLG because it is costly to run (Reiter, 2025), and most of the
approaches described below are intrinsic. This section reviews automatic metrics (Section 2.3.1),
human evaluation (Section 2.3.2), and LLM-as-a-judge (Section 2.3.3), in which an LLM is
prompted to assess generated text.
2.3.1   Automatic Metric-based Evaluation
Automatic metrics evaluate generated text without human intervention, returning a numeric score
that is inexpensive to compute and straightforward to reproduce (Sai et al., 2022; Reiter, 2025).
Table 2.3 groups these metrics by what the output is compared against.

Metric family            Compared against         Examples
Reference-based          Reference(s) only        Surface-level: BLEU, ROUGE, METEOR, chrF;
                                                  Embedding-based: BERTScore;
                                                  Learned: BLEURT
Input and references     Input context and ref- PARENT, RG, CS, CO
                         erence(s)
Reference-free           Input only               NLI-based, QA-based

     Table 2.3: Common automatic metrics. This is not a complete list; Schmidtova et al. (2024)
     provide a comprehensive survey of automatic metrics used in NLG evaluation.


Reference-based Metrics
A reference-based automatic metric compares a system output o against one or more human-written
reference texts {r1 , . . . , rn }, treated as a gold standard, and assigns higher scores when o is more
similar to the references (Gehrmann et al., 2023). These metrics vary in how they measure similarity
to the reference text.
     The simplest approach is to compare strings directly using measures such as edit distance,
which counts the number of edits needed to match the reference (Reiter, 2025). BLEU (Papineni
et al., 2002) and ROUGE (Lin, 2004) compute n-gram matches (precision and recall) between the
output and the references to capture surface-level similarity. METEOR (Banerjee and Lavie, 2005)
extends this by incorporating stemming and synonym matching. Character-level metrics such as
chrF (Popović, 2015) instead score character n-gram overlap, which makes them less sensitive to
differences in word form and tokenisation.
     The rise of deep learning models shifted attention toward embedding-based metrics such
as BERTScore (Zhang et al., 2019), which measure semantic similarity using contextual word
embeddings (see semantically related and unrelated words in Figure 2.4), comparing output and
reference tokens by meaning rather than exact lexical matches. Learned metrics such as BLEURT
(Sellam et al., 2020) are trained on human ratings to predict human judgements directly, building on
a BERT model (Devlin et al., 2019) with an added regression layer rather than computing similarity
based on n-gram matching or embedding distance. Trained metrics generally correlate better with
human judgements, but string-based metrics remain more interpretable, which helps developers
diagnose why a system receives a poor score (Reiter, 2025).

2.3. E VALUATION OF DATA - TO -T EXT NLG S YSTEMS                                                   49

Metrics using the Input and References
A generated summary can score well on similarity metrics yet still misrepresent the input data.
Some metrics were developed to use the input as context, comparing the output against the input
as well as the reference; such metrics are termed context-dependent (Sai et al., 2022). PARENT
(Dhingra et al., 2019a) is a table-to-text metric that compares an output against both the references
and the input table, rewarding n-grams that are supported by the table even when they are absent
from the reference. For basketball box-score summaries, Wiseman et al. (2017a) proposed relation
generation (RG), content selection (CS), and content ordering (CO). These metrics are computed
by using an information-extraction system to extract records from the generated summary, where
each record links an entity to a value of a given type, such as a team and its points scored. RG
measures the precision of these records against the input data (whether the records are correct),
while CS measures precision and recall against the reference text (which records are selected) and
CO measures how well the content ordering matches the reference based on Damerau-Levenshtein
distance (Brill and Moore, 2000).
Reference-free Metrics
Reference-based metrics require human involvement to create and verify the references, which
makes them expensive to obtain. A single reference is not always sufficient because the information
in the input can be expressed in many different ways (Ito et al., 2025). Reference-free metrics avoid
human-written references and evaluate the generated output directly against its source input; for
example, Mehri and Eskenazi (2020) used this approach in dialogue generation.
     In data-to-text, Dušek and Kasner (2020) used natural language inference (NLI), which takes a
premise and a hypothesis and determines whether the premise entails or contradicts the hypothesis,
or whether their relation is neutral. They applied NLI in both directions on the E2E restaurant-
domain task: whether the output entails each input fact to detect omissions, and whether the input
entails the output to detect hallucinations. For example, the input contains the facts that ‘Blue Spice
is a pub and is by the riverside,’ while the generated output reads ‘You can bring your kids to Blue
Spice in the riverside area.’ The metric detects the omitted fact that Blue Spice is a pub and the
hallucinated information about kids.
     In Data-QuestEval, Rebuffel et al. (2021) took a question-answering approach, which generates
questions from both the structured input and the output and checks whether each can be answered
from the other; the metric was evaluated on the WebNLG and WikiBio datasets. Kasner and Dušek
(2024) used a reference-free metric based on G PT-4 to detect errors in data-to-text outputs by
checking the facts against the structured input. Using a large language model (LLM) as an evaluator
is a reference-free approach, and is discussed further in Section 2.3.3.
2.3.2   Human evaluation
Human evaluation is one of the most reliable ways to assess NLG systems. It is also expensive,
time-consuming, and requires annotators with domain expertise (van der Lee et al., 2019). Belz
et al. (2020) classify human evaluation methods by disentangling what is evaluated (the aspect
of quality called the quality criterion) from how it is evaluated (through the evaluation mode and
experimental design):

    • What is evaluated. Papers use the same criterion name with different definitions and different

2.3. E VALUATION OF DATA - TO -T EXT NLG S YSTEMS                                                      50

      names with the same definition (Howcroft et al., 2020; Belz et al., 2020, 2025). For example,
      accuracy was mapped to four different normalised criteria (Howcroft et al., 2020). Building
      on this line of work, Belz et al. (2025) organised the quality criteria found in existing NLP
      evaluations into a taxonomy with standard names and definitions, the Quality Criteria for
      Evaluation Taxonomy (QCET).

    • How it is evaluated. In an absolute evaluation, evaluators see outputs from one system at a
      time. In a relative evaluation, they see outputs from several systems side by side and usually
      rank them or state a preference (Belz et al., 2020). The intrinsic and extrinsic distinction
      mentioned in Section 2.3 is also part of how an evaluation is carried out (Belz et al., 2020).

     The common types of human evaluation described in Reiter (2025) are subjective rating or
ranking, error annotation, and task performance. These types are common combinations of the
properties above, but other combinations are also possible. Rating can be absolute or relative,
ranking is relative, and error annotation is usually absolute. Rating, ranking, and error annotation
are intrinsic, while task performance is extrinsic.
Rating and Ranking
In rating, annotators rate outputs from one (absolute) or more (relative) NLG systems against either
the input data or reference texts on quality criteria such as fluency and accuracy. Ratings are mostly
collected on a Likert scale, typically with five points though the number varies (van der Lee et al.,
2019). For example, Harkous et al. (2020) rated fluency on a seven-point scale, presenting multiple
NLG system outputs for the same input so annotators scored them relative to one another. In
ranking (relative), annotators order outputs from best to worst rather than scoring each in isolation.
Tang et al. (2022) used best-worst scaling on news summarisation datasets and found it to be a
more reliable measure of factual consistency than Likert rating.
Error Annotation
Like rating, error annotation is also an absolute and intrinsic evaluation, but the rating instrument
differs. Annotators, often with domain expertise, mark the inaccurate spans of an output and classify
them by type, and in some cases by severity level (Reiter, 2025). This identifies the specific errors
in an output rather than producing a single overall score (van Miltenburg et al., 2021), which is
central to evaluating factual accuracy in this thesis. For example, MQM (Multidimensional Quality
Metrics) is a widely used error-annotation framework in machine translation (Lommel et al., 2013);
Freitag et al. (2021) built on this framework in a large-scale study with professional annotators
labelling errors by type and severity. For data-to-text, Thomson and Reiter (2020) proposed an
error-annotation methodology with a set of error categories, which they demonstrated on basketball
game summaries. Such annotation schemes are often domain-dependent, with categories tailored to
the application, such as a category for medical acronyms that are not universally recognised when
summarising doctor-patient consultations (Moramarco et al., 2022; Reiter, 2025).
     This thesis builds on the methodology of Thomson and Reiter (2020) to develop the annotation
protocol in Chapter 3 (Section 3.3). In QCET, the criterion closest in name to factual accuracy is
factual truth, but it is judged against an external frame of reference (Belz et al., 2025). As this thesis
judges output content only against the input, factual accuracy here falls under the QCET branch for
correctness of output content relative to the input. It checks only what the output states and does

2.3. E VALUATION OF DATA - TO -T EXT NLG S YSTEMS                                                                 51

not assess omissions of input content. The original protocol also allows facts to be checked against
sources beyond the input, which is closer to factual truth. Section 3.3.3 describes how this thesis
differs from the original protocol.

Task Performance
In task-based evaluation (extrinsic), annotators use the system’s output to carry out a downstream
task, and the system is judged by how well they do, for example, whether clinicians make better
decisions from generated summaries of patient data (Reiter, 2025). Such evaluations are costly and
are used less often than rating or error annotation.

Reproducibility
Human evaluations are often difficult to reproduce, as papers do not always report enough infor-
mation about the evaluation setup. Belz et al. (2023) reviewed NLP human evaluation papers and
found that none of the papers provided sufficient information for reproducibility on their own. In
13% of the cases, when contacted, the authors supplied the minimal information needed to attempt
a reproduction study. The ReproGen and ReproNLP shared tasks18 conduct reproducibility studies
that repeat the same evaluations under a common protocol (Belz et al., 2026). These studies use
the Human Evaluation Data Sheet (HEDS)19 , a standardised template for recording the details of a
human evaluation, now in its third version (Belz and Thomson, 2025). The shared tasks measure
which factors affect reproducibility, such as crowd workers versus other participants or absolute
versus relative evaluations. From this information, as well as the observed methodological problems,
researchers can make judgements on which properties to use for future evaluations, supported by
standard tools such as HEDS and QCET (Belz and Thomson, 2025; Belz et al., 2025; Thomson
et al., 2026).

2.3.3     LLM-as-a-Judge
LLM-as-a-judge emerged to combine the strengths of two evaluation approaches (Gu et al., 2026).
Human evaluation is fine-grained and can identify specific errors using domain knowledge, but it is
costly and hard to scale. Automatic metrics are cheap and scalable but many rely on similarity to
references and can miss factual errors. An LLM judge takes the output to be assessed along with a
prompt specifying the evaluation criteria, and returns a judgement as a score, a yes/no decision,
a pairwise comparison, or a multiple-choice selection (Gu et al., 2026). The criteria are given
as a natural-language prompt, which allows LLM judges to generalise across tasks and produce
interpretable judgements, handling more complex evaluation tasks than automatic metrics (Li et al.,
2024a).
      This thesis gives the LLM judge the same error annotation protocol as the human annotators
(Section 6.7 of Chapter 6). The judge marks and categorises individual errors in the output (Kasner
and Dušek, 2024) and also gives a free-text explanation for each error. This approach is a qualitative
use of LLM judges that reports issue types instead of a single score (Chirkova et al., 2026).

  18 ReproGen, the Shared Task on Reproducibility of Human Evaluations in NLG: https://reprogen.github.io/

2021/ and https://repronlp.github.io/
  19 Researchers answer a standard set of mostly multiple-choice questions about their evaluation, so that reports are

comparable across experiments: https://nlp-heds.github.io/

2.4. C ONCLUSION                                                                                  52

Choice of Judge Model
Closed-source models such as G PT-4, G PT-4 O, Claude, and Gemini are the most common choice
of judge, and can agree with human evaluation when an appropriate prompt is used (Zheng et al.,
2023; Gu et al., 2026). However, a poorly designed prompt can change the judgements and lower
agreement with human evaluation (Gu et al., 2026). Open-source models fine-tuned for evaluation,
such as Prometheus 2 (Kim et al., 2024), offer a more reproducible alternative to closed-source
judges, but an empirical study of four fine-tuned judges (JudgeLM, PandaLM, Auto-J, and the
earlier Prometheus) found they do not generalise well beyond their training data (Huang et al.,
2025).
Model Bias
LLM judges are prone to several biases (Ye et al., 2025). They can favour their own outputs or
those of models from the same family, known as self-preference bias (Panickssery et al., 2024).
They are also sensitive to the order in which candidates are presented (position bias) and tend to
prefer longer responses (verbosity bias) (Ye et al., 2025). It is important to select a judge from a
different model family and to control for these effects in the prompt to reduce these biases.
Meta-evaluation
Human evaluation is the gold-standard approach, so meta-evaluation validates an LLM judge by
how closely it agrees with human annotations (Li et al., 2024a). It treats the judge as an additional
annotator, applying agreement measures such as accuracy, Cohen’s κ, and rank correlations like
Spearman’s ρ and Kendall’s τ for ordinal judgements. When the judge marks error spans, its spans
are compared with the human-annotated spans using precision, recall and F1, as in Section 6.7.

2.4      Conclusion
This chapter reviewed how data-to-text systems developed from rule-based to statistical and neural
approaches, what inputs they receive, and how their output is evaluated.
Generation
Section 2.1 reviewed rule-based, statistical, and neural approaches. Rule-based systems such as
SumTime (Sripada et al., 2002), RoadSafe (Turner et al., 2008a), and BabyTalk (Portet et al., 2009)
divide generation into pipeline stages. Their signal analysis and data interpretation stages remove
noise from the input and interpret it before the system generates any text. These systems offer
strong control and transparency, but they are costly to build and maintain.
      Statistical and hybrid approaches, such as pCRU (Belz, 2007) and the generation system of
Angeli et al. (2010), learned some generation decisions from corpora, but they still required feature
engineering and alignments between inputs and output texts for each new domain.
      Neural models, from RNN encoder-decoders (Bahdanau et al., 2014) to Transformers (Vaswani
et al., 2017), pretrained language models (Raffel et al., 2020), and LLMs (Brown et al., 2020),
are end-to-end models that map the input directly to output text. They generate fluent text, but
they have no separate stage that validates the input. As a result, problems in the input can lead to
factual errors in the output. Earlier work reduced these errors by changing the model or the training
data; for example, Puduppully et al. (2019) added an explicit content planning stage to a neural
model, and Kasner and Dušek (2022) trained on clean synthetic data instead of noisy human-written

2.4. C ONCLUSION                                                                                  53

references. However, none of these approaches eliminated factual errors. Kasner and Dušek (2024)
found that more than 80% of LLM outputs contained at least one semantic error.
Input
Section 2.2.1 described three properties of the input that affect how accurately a neural system
generates text from it: quality, complexity, and structure. For input quality, cleaning the input-
reference pairs in the training data of E2E (Dušek et al., 2019) and RotoWire (Wang, 2019) improved
the factual accuracy of the generated output. Input complexity comes from long, schema-rich
inputs, time-series data, output length, and numerical reasoning. For input structure, Kawarada
et al. (2024) found that the input format affected output quality, whereas Howcroft et al. (2024)
found little difference between attribute-value pairs and RDF triples. The input types reviewed in
Section 2.2.2 range from simple feature-value pairs in E2E and WikiBio to RDF triples, tables, and
semi-structured data logs. This thesis focuses on two of them: ToTTo tables, which vary in their
schema, and NBA play-by-play logs, which contain more than 450 records per game. The earlier
studies on input quality used datasets with a fixed schema, and the two studies on input structure
did not examine long inputs.
Evaluation
Section 2.3 reviewed three approaches to evaluating data-to-text output: automatic metrics, human
evaluation, and LLM-as-a-judge. Automatic metrics are inexpensive and easy to reproduce, but
they return a single score for each output. Many of them, such as BLEU (Papineni et al., 2002),
measure similarity to a reference text, so an output can score well and still misrepresent the input.
Human evaluation includes rating, ranking, error annotation, and task performance (Reiter, 2025).
Of these, error annotation addresses this limitation most directly: annotators mark each error span
in the output and assign it to a category. This approach is central to evaluating factual accuracy in
this thesis. Its error categories are often tailored to one domain; for example, Thomson and Reiter
(2020) developed their protocol for basketball box-score summaries. Human annotation is also
expensive and time-consuming (van der Lee et al., 2019). LLM judges aim to reduce this cost while
keeping the detail of human evaluation (Gu et al., 2026). However, their judgements depend on the
prompt, and they are prone to biases such as self-preference (Panickssery et al., 2024). An LLM
judge must therefore be validated against human annotation, for example by comparing the error
spans it marks with the spans that human annotators mark (Li et al., 2024a).
Position of this thesis
Chapter 3 adapts the protocol of Thomson and Reiter (2020) to evaluate the output text only against
the input, and Chapter 4 applies it to the ToTTo Politics domain (RQ1). Chapter 5 examines how
input quality affects factual errors in these tables, which vary in their schema (RQ2). Chapter 6
examines how input structure affects factual errors in long NBA play-by-play logs (RQ3), and
compares LLM judges with human annotators on error spans and categories (RQ4). Unlike the
earlier work reviewed in this chapter, this thesis keeps the model fixed and examines how the quality
and structure of the input affect factual errors.

Chapter 3


Evaluation Methodology

Evaluation in Natural Language Generation (NLG) assesses the quality of generated outputs by
determining whether they are acceptable for a given use case (Reiter, 2025), and by identifying
where a system fails so that it can be improved. As neural NLG systems have become increasingly
fluent, the errors in their outputs have become subtler and more difficult to detect using reference-
based automatic metrics (Sundararajan et al., 2022; Ito et al., 2025). This motivates the first research
question (RQ1), which asks how an error annotation protocol can be adapted for human evaluation
to reliably identify and categorise factual errors that automatic metrics could miss in data-to-text
outputs.
      In this thesis, factual accuracy refers to whether the facts stated in the output are grounded
in the provided input data; the terms factual accuracy and faithfulness to the input are used
interchangeably.
      This chapter sets out the evaluation methodology adopted in this thesis. Section 3.1 defines
hallucination and distinguishes between intrinsic and extrinsic hallucinations, which provides the
basis for understanding a few common errors in neural model outputs. Section 3.2 examines the
limitations of existing evaluation practices that motivate human error annotation. Section 3.3
introduces the manual error-annotation protocol and the guidelines that allow the protocol to be
adapted across different domains. Section 3.4 shows how the same error-annotation methodology
can be extended to LLM-as-judge evaluation, which complements human evaluation.

3.1      Hallucination and Factual Errors
Neural models are prone to generating content that is unfaithful to the given input, commonly
referred to as hallucination1 ; it is the most significant problem the evaluation methodology in this
thesis must detect.
      Following the definition of Maynez et al. (2020) for abstractive summarisation, this thesis
defines hallucination for data-to-text. Given input data D (a table or event log) and a generated
output text T , the output T is hallucinated if it contains at least one span wi . . . wi+ j of words
or numeric values that D does not support. The output may still contain paraphrases or content
inferable from D; these do not count as hallucinations.
    1 Smith et al. (2023) argue that the term hallucination is anthropomorphic, as it implies a sensory perception and

a subjective experience that LLMs do not have, and propose confabulation as a more accurate term. Confabulation
describes the mistaken reconstruction of information from prior knowledge and context, which reflects the probabilistic
nature of the transformer architecture (see Section 2.1.4) and produces plausible but non-factual detail in the LLM-
generated text. Both terms are borrowed from human neurocognition. This thesis uses the term hallucination, following
its established use in the NLG literature.

3.1. H ALLUCINATION AND FACTUAL E RRORS                                                                                 55


Input document: The Richmond Park and North Kingston MP said he was “honoured” after winning
70% of the 9,227 votes cast using an online primary system. [. . . ]
Mr Goldsmith’s main rival is likely to be Labour’s Sadiq Khan. [. . . ]
Mr Goldsmith, who was the favourite for the Tory nomination, balloted his constituents earlier this
year to seek permission to stand.
At the very point of his entry into the race for London mayor, Zac Goldsmith’s decision revealed two
big characteristics. [. . . ]
Mr Goldsmith – who first entered Parliament in 2010 – told the BBC’s Daily Politics that he hoped his
environmental record would appeal to Green and Lib Dem voters and he also hoped to “reach out” to
UKIP supporters frustrated with politics as usual and the UK’s relationship with the EU.
Zac Goldsmith Born in 1975, educated at Eton and the Cambridge Centre for Sixth-form Studies. [. . . ]
Mr Goldsmith, who has confirmed he would stand down from Parliament if he became mayor, triggering
a by-election, said he wanted to build on current mayor Boris Johnson’s achievements. [. . . ]
Both Mr Khan and Mr Goldsmith oppose a new runway at Heathrow airport. [. . . ]
Current mayor Boris Johnson will step down next year after two terms in office. He is also currently the
MP for Uxbridge and South Ruislip. Some Conservatives have called for an inquiry into the mayoral elec-
tion process after only 9,227 people voted – compared with a 87,884 turnout got the Labour contest. [. . . ]

 Gold reference:      Zac Goldsmith will contest the 2016 London mayoral election for the Conservatives, it
                      has been announced.
 Output 1:            UKIP leader Nigel Goldsmith has been elected as the new mayor of London to elect a
                      new Conservative MP.
 Output 2:            Former London mayoral candidate Zac Goldsmith has been chosen to stand in the
                      London mayoral election.
 Output 3:            Former London mayor Sadiq Khan has been chosen as the candidate to be the next
                      mayor of London.
 Output 4:            Conservative MP Zac Goldwin’s bid to become Labour’s candidate in the 2016
                      London mayoral election.
 Output 5:            Zac Goldsmith has been chosen to contest the London mayoral election.

     Figure 3.1: Hallucination in abstractive summarisation on the XSum dataset (Narayan et al.,
     2018), adapted from Maynez et al. (2020), with the gold reference and outputs 1–5 from different
     neural summarisation systems. Bold text marks relevant input facts; blue marks supported content
     from the input, while red marks hallucinated content.


     Maynez et al. (2020) categorise two types of hallucinations based on the information source,
which is the input document in their work2 . Both types are shown in Figure 3.1:

    • An intrinsic hallucination misrepresents an entity or other factual information present in the
      input (Maynez et al., 2020). Figure 3.1 shows several hallucinated phrases in red. Output 2
      calls Zac Goldsmith a ‘Former London mayoral candidate’ and output 3 calls Sadiq Khan a
     ‘Former London mayor’. Both leaders’ names are present in the input, but it does not mention
      these roles. Output 4 also describes Goldsmith as ‘Labour’s candidate’, although the input
      identifies him as the Conservative candidate.

    • An extrinsic hallucination introduces an entity or information not found in the input (Maynez
      et al., 2020). In Figure 3.1, output 1 introduces the name ‘Nigel’ and output 4 introduces
     ‘Goldwin’, neither of which appears in the input. Extrinsic hallucinated content may still
      be factually correct as world knowledge: both output 4 and the gold reference add the year
     ‘2016’, which is correct in this case even though the input does not state it. However, extrinsic
  2 In this thesis, the source is the input data, so hallucination is judged against the input, not real-world facts.

3.2. L IMITATIONS OF E XISTING E VALUATION P RACTICES                                                               56

        hallucinated content is not always correct; Maynez et al. (2020) report that over 90% of
        extrinsic hallucinations are erroneous, such as the invented name ‘Conservative MP Zac
        Goldwin’.

      Maynez et al. (2020) find that hallucinations appear in over 70% of single-sentence summaries,
with the majority being extrinsic. Although this study concerns abstractive summarisation of text, it
overlaps with complex data-to-text tasks studied in this thesis. Similar errors appear in the ToTTo
outputs in Chapters 4 and 5 and in the NBA summaries in Chapter 6.
      These hallucination types provide a useful starting point for evaluating factual accuracy in
neural outputs. To detect hallucinations, human annotators manually validate each span of the
output against the input and can identify detailed error patterns that automatic metrics miss.

3.2      Limitations of Existing Evaluation Practices
Section 2.3.1 reviewed the automatic metrics commonly used in NLG evaluation; this section
examines their limitations for measuring factual accuracy. In a systematic survey of NLG evaluation
practices, Schmidtova et al. (2024) report that 98 out of 102 NLG papers in their analysed sample
used automatic metrics, while only 53 papers reported both automatic and human evaluation. Their
analysis also shows that reference-based automatic metrics remain the dominant type, despite the
limitations discussed below.
3.2.1     Reference-based Evaluation Metrics
Automatic metrics assign a single aggregate score to a generated output, the candidate. In reference-
based metrics, this score is measured as the similarity between the output and one or more
human-written or human-verified references; the similarity can be at the word level (lexical overlap
metrics such as BLEU (Papineni et al., 2002), ROUGE (Lin, 2004), and METEOR (Banerjee and
Lavie, 2005)), at the meaning level (BERTScore (Zhang et al., 2019)), or a learned prediction of
human judgement (BLEURT (Sellam et al., 2020)). Other metrics such as PARENT (Dhingra et al.,
2019a) and Relation Generation (RG) (Wiseman et al., 2017a,b)3 compute this score against both
the input and the reference for data-to-text tasks (see Section 2.3.1).
      Reference-based evaluation treats the reference as accurate and gold-standard. However, the
output space for NLG tasks is large and open, and it cannot be captured by a limited number of
references (Gehrmann et al., 2023). Sheng et al. (2024) show that reference-based metrics can
assign substantially different scores when references express the same meaning in different sentence
structures, which makes evaluation sensitive to the choice of reference. References can also contain
errors; for example, Thomson et al. (2023) found a mean of 1.58 factual errors per human-authored
basketball summary, showing that human-written references are not completely error-free.
3.2.2     Reference-free Evaluation Metrics
Reference-free metrics eliminate the need for human-written references and assess the candidate
directly against the input (Ito et al., 2025). As discussed in Section 2.3.1, the natural language
inference (NLI) approach of Dušek and Kasner (2020) checks whether the input supports the
candidate output rather than comparing it to a reference. Based on which NLI checks pass, the
  3 The arXiv version of Wiseman et al. (2017b) is cited in addition to the published version because its appendix gives

more details on RG.

3.3. H UMAN E RROR A NNOTATION P ROTOCOL                                                                      57

metric labels a candidate as OK, a hallucination, an omission, or both, and returns a confidence score
(defined as the minimum of the entailment probabilities). Dušek and Kasner (2020) acknowledge
that this NLI approach was validated on the E2E and WebNLG datasets and that further work is
needed for longer and more complex data-to-text tasks. Moreover, Sheng et al. (2024) find that
reference-free metrics correlate more closely with human judgements than reference-based metrics,
but their performance varies across tasks, and their agreement weakens as the candidate quality
increases. LLM-as-a-Judge is another type of reference-free evaluation, in which a large language
model is prompted with evaluation criteria and evaluates the candidate output against the input (Liu
et al., 2023).

3.2.3    Benchmarks and Shared Tasks
Benchmarks support comparisons between systems on a common task through a public leaderboard,
but they can also lead the field to over-rely on metrics that do not measure the intended property
(Gehrmann et al., 2023). Data-to-text benchmarks such as ToTTo (Parikh et al., 2020) and WebNLG
(Gardent et al., 2017b) rank systems by automatic metric scores that do not directly reflect factual
accuracy. Shared tasks, in which multiple systems are evaluated on a common benchmark, have
exposed this gap; for example, in the accuracy evaluation shared task of Thomson and Reiter (2021)
on basketball summaries, the automatic evaluation methods struggled to detect semantically or
pragmatically complex errors, such as those involving computation or inference.
      Across these metric families, automatic metrics do not identify individual errors, i.e., the
specific spans that are unfaithful to the input. Two candidates with the same score may contain very
different errors, and a high score does not show that a candidate is factually accurate.

3.3     Human Error Annotation Protocol
While the majority of evaluation methods focus on leaderboard performance and identifying the
best model, it is important to detect the errors a model makes and report them (Gehrmann et al.,
2023). To this end, this thesis evaluates factual accuracy through a manual error-annotation protocol,
i.e., identifying factual errors at the span level and categorising them by type. This removes the
dependence on reference texts, which are costly to produce and not always reliable, so the protocol
suits reference-free settings. It also allows experiments with more complex data-to-text summaries,
such as the NBA play-by-play data, which is more complex than the box-score data (Section 2.2.2).
      It is worth noting that human evaluation itself has often suffered from inconsistent definitions
and reporting (Howcroft et al., 2020), and that errors in NLG output are often underreported (van
Miltenburg et al., 2021). Translation quality assessment faced a similar problem of inconsistent
definitions and addressed it with Multidimensional Quality Metrics (MQM)4 . Using MQM, Freitag
et al. (2021) found that professional translators ranked systems substantially differently from
WMT crowd workers and showed a clear preference for human translations over machine output.
The protocol used here follows a similar fine-grained approach for NLG, adapting the scheme
of Thomson and Reiter (2020) by explicitly defining each error category and documenting the
complete annotation procedure. This thesis complements the manual error-annotation protocol with
automatic metrics (Chapter 4) and an LLM-as-judge evaluation (Section 6.7 of Chapter 6).
   4 Lommel et al. (2013) introduced MQM as a catalogue of over 100 error types, from which evaluators choose the

error types relevant to their task.

3.3. H UMAN E RROR A NNOTATION P ROTOCOL                                                                   58


    Category                    Error Analysis        Input Quality Study      Input Structure Study
                                (ToTTo Politics       (ToTTo Politics in       (NBA play-by-play in
                                in Chapter 4)         Chapter 5)               Chapter 6)
    NUMBER                      ✓                     ✓                        ✓
    NAME                        ✓                     ✓                        ✓
    WORD                        ✓                     ✓                        –
        WORD - OBJECTIVE        –                     –                        ✓
        WORD - SUBJECTIVE       –                     –                        ✓
    CONTEXT                     ✓                     ✓                        ✓
    OTHER                       ✓                     ✓                        ✓
    NOT- CHECKABLE              ✓                     –                        ✓
    ADDITION                    –                     ✓                        –
    DATE - DIMENSION            ✓                     ✓                        –
    NON - ENGLISH               ✓                     ✓                        –

     Table 3.1: Error categories and how each is applied across the three studies. A tick (✓)
     marks a category used in that study, and a dash (–) marks a category not used. In the input quality
     study, ADDITION replaces NOT- CHECKABLE. In the NBA play-by-play study, the WORD
     category is split into WORD - OBJECTIVE and WORD - SUBJECTIVE.


     The protocol builds on the gold-standard methodology of Thomson and Reiter (2020), devel-
oped for basketball game summaries and extended for complex data-to-text generation in Thomson
et al. (2023), a study to which the author contributed. This thesis adapts the protocol further to the
ToTTo Politics domain and to NBA play-by-play summaries. An annotator with relevant domain
knowledge reads the input and the generated output, marks each erroneous span of text, assigns it
to an error category, and, where needed, adds a free-text remark with the suggested correct span.
3.3.1    Error Categories
The protocol adapts the scheme of Thomson et al. (2023) around a stable core of NAME, NUMBER,
WORD , NOT- CHECKABLE and OTHER categories, which are refined for each study; for example,
WORD is split into WORD - OBJECTIVE and WORD - SUBJECTIVE for NBA play-by-play game
summaries (Chapter 6). Other categories are added, removed, or refined as needed, and Table 3.1
shows which apply in each study.
     The following list defines each category, with examples from the ToTTo Politics domain texts
and the NBA game summaries.
    • NUMBERU : A number error is an incorrect numerical value, including statistics, scores,
        percentages, ordinals, and numbers written as words.
          – ToTTo Politics: an incorrect number of seats, votes, or percentage of votes. For example,
             “Wade-Brown won the 2010 Wellington City mayoral election by a margin of 1,354
             votes”, the margin “1,354” is a NUMBER error. Chapter 4 discusses further examples
             with their input tables and annotated output spans.
          – NBA game summaries: an incorrect score or statistic. In play-by-play summaries, a “14–
             0 run” for an actual 12–2 run counts as two NUMBER errors. In box-score summaries
             (Figure 3.2), the first-half scores “59” and “42” are NUMBER errors.
    • NAMEN : A name error is an incorrect proper noun.

3.3. H UMAN E RROR A NNOTATION P ROTOCOL                                                         59

        – ToTTo Politics: an incorrect party, leader, place (electorate), or ambassador. For
          example, in “Urban Ahlin is the Deputy Speaker of the Riksdag”, the name “Urban
          Ahlin” is a NAME error, as the input gives Tobias Billström (Chapter 4).
        – NBA game summaries: an incorrect player, team, city, stadium, or day of the week, for
          example “Jalen Champagnie” for Julian Champagnie. Days of the week are always
          NAME errors, not WORD errors.

   • WORDW : A word error is an incorrect content word, such as a verb, preposition, adjective,
     or adverb, that is neither a name nor a number. The original protocol of Thomson et al. (2023)
     uses a single WORD category, which this thesis keeps for the ToTTo Politics domain.
        – ToTTo Politics: common errors in this data include incorrect verbs (“won”, “defeated”,
          “lost”, “succeeded”), adjectives (“current governor”), and prepositions (“since”, “in”).
        – NBA game summaries: in NBA play-by-play summaries, where wording errors are more
          varied, WORD is split into WORD - OBJECTIVE and WORD - SUBJECTIVE, as described
          below:
                                      Wo
            * WORD-OBJECTIVE : an incorrect word that the input contradicts, for example
              “The Grizzlies out-scored the Suns in the first half”, when the input clearly shows
               the Suns scored more in that period, or “free throw” when the play-by-play data
               records that the player scored a layup.
                                        Ws
            * WORD-SUBJECTIVE : an evaluative or opinion-based word that cannot be
              verified against the input, such as “pivotal moment” or “highlight of the game”.
               This category is different from NOT- CHECKABLE: a WORD - SUBJECTIVE error is a
               subjective phrase, whereas a NOT- CHECKABLE span is a factual claim that would
               require information beyond the input to verify.
   • CONTEXTC : A context error occurs when facts or entities from the input are combined
     or presented in a way that leads to an incorrect interpretation. It is not a straightforward
     NUMBER , NAME , or WORD error. Chapter 4 followed the original definition of Thomson
     et al. (2023), which overlapped with the NAME and WORD categories. To reduce this
     overlap, Chapter 5 applies a narrower rule and marks a span as CONTEXT only when the
     error combines correct entities into an incorrect relation and no other category describes it.
     Chapter 6 restricts CONTEXT to a single player-specific scenario: the summary presents a
     player as part of a team or game he did not play for. Other errors that the original protocol
     would mark as CONTEXT are given one of the remaining categories (Section 3.3.3).
        – ToTTo Politics: for example, the output “In the 2006 election for mayor of Florence
          Pendleton, Michael D. Brown received 62,415 votes while Philip Pannell received
          21,552 votes and write-in candidates received 1,363 votes” contains two CONTEXT
          errors. “for mayor of Florence Pendleton” treats Florence Pendleton, a person named
          in the input, as the jurisdiction of the election. “write-in candidates” implies more than
          one write-in candidate, which the input does not support.
        – NBA game summaries: for example, “The Suns had six players reach double figures.
          Mike Conley led the way with 24 points”, where Conley scored 24 points but did not
          play for the Suns.

3.3. H UMAN E RROR A NNOTATION P ROTOCOL                                                            60


The Memphis Grizzlies defeated the Phoenix Suns (102-91) at the Talking Stick Resort ArenaN
in Phoenix. The Grizzlies had a strongWo first half where they out-scoredWo the Suns 59U -42U .
Marc Gasol scored 18 points, leadingWo the Grizzlies. Isaiah Thomas addedC 15 points, he is
averaging 19 points on the season so farX .

List of errors:
   – Talking Stick Resort ArenaN : incorrect named entity, should be US Airways Center.
   – strongWo : objective word error, the Grizzlies were behind (46–52) at half-time, so the first
     half was not strong for them.
   – out-scoredWo : objective word error, the Suns had a higher score in first half.
   – 59U : incorrect number, should be 46.
   – 42U : incorrect number, should be 52 .
   – leadingWo : objective word error. Marc Gasol did not lead the Grizzlies, Mike Conley did
     with 24 points.
   – Isaiah Thomas addedC : context error. Thomas played for the Suns, but context implies he
     played for the Grizzlies and added to their score.
   – averaging 19 points on the season so farX : not checkable. This is hard and time consuming
     to check as the information is not present in this exact form in data sources.

    Figure 3.2: Example text with error annotations, adapted from Thomson et al. (2023),
    where the WORD category is relabelled as WORD - OBJECTIVE. For readability, error spans
    are marked in colour, and superscripts N, U, WO, C, and X denote NAME, NUMBER, WORD -
    OBJECTIVE , CONTEXT , and NOT- CHECKABLE , respectively. Corrections and explanations are
    not required, but are included here for clarity. Box score data for this game is available at
    https://www.basketball-reference.com/boxscores/201411050PHO.html.




    • NOT-CHECKABLEX : An assertion that cannot be verified against the input.
         – ToTTo Politics: content not present in the input table, its metadata, highlighted cells, or
           headers. In the input-quality study (Chapter 5), this category is replaced by ADDITION.
         – NBA game summaries: the input is the current game’s per-period, box-score, and play-
           by-play data; for example, “They came into this game as 10-point favourites” requires
           information beyond it.
    • ADDITIONA : Content added in the output that diverges from the input’s topic or is unsup-
      ported by the input. This category is used only in the input-quality study (Chapter 5) for the
      ToTTo Politics domain. For example, in “The 2007 Algerian legislative election was held on
      17 May 2007. 24 political parties won a total of 389 seats in the National Assembly”, the
      date “17 May 2007” is an ADDITION error, as it is not provided in the input.
    • DATE-DIMENSIOND : An incorrect date, month, or year. This category is specific to the
      ToTTo Politics domain.
    • NON-ENGLISHNE : Unicode characters in non-English names that are replaced with special
      characters or omitted. This category is specific to the ToTTo Politics domain and applies only
      to the models that produce this error, such as the T5 models.
    • OTHERO : Any mistake not covered by the categories above, in both the ToTTo Politics and

3.3. H UMAN E RROR A NNOTATION P ROTOCOL                                                             61

        NBA domains. This includes grammatical errors (a missing article ‘a’, ‘an’, or ‘the’, or an
        incorrect linking verb), punctuation errors (a missing apostrophe in a name), and garbage
        span (gibberish or uninterpretable text).
     Figure 3.2 shows a worked example with several of these error types annotated.
Distinguishing overlapping categories. Some error categories may seem to overlap. Table 3.2 sets
out the boundaries the protocol applies.

 Overlapping          How to distinguish them
 categories
 WORD - OBJ vs.       An objective word error is clear from the input (“the Grizzlies outscored the
WORD - SUBJ           Suns” when the scores show the Grizzlies scored fewer points), whereas a
                      subjective word error is an opinion the input cannot confirm (“provided a
                      spark”). Annotators did not always agree on subjective phrases.
 WORD - SUBJ vs.      A subjective word error has no factual answer, whereas a not-checkable span
 NOT- CHECK           is a factual claim whose answer requires information beyond the input
                      (“averaging 19 points on the season so far”).
 CONTEXT vs.          A context error presents facts or entities from the input in a relation that the
 NOT- CHECK           input does not support (“Mike Conley led the way with 24 points” in a
                      paragraph about the Suns, when Conley actually scored 24 points but played
                      for the Grizzlies), whereas a not-checkable span needs information beyond
                      the input.
 WORD vs.             A word error is a single incorrect word, such as a verb, preposition, adjective,
 CONTEXT              or adverb. A context error has correct words and entities but combines them
                      into a false relation. In the boundary case, where a span could be read either
                      way, the error is marked WORD when a single incorrect word causes it, and
                      CONTEXT when every word is correct but the relation between them is false.

 CONTEXT vs.          A context error uses facts that are present in the input but combines them into
ADDITION              a false relation, whereas an addition error introduces content that is not in the
                      input at all, such as a date or a name the model has added.
 NOT- CHECK vs.       NOT- CHECKABLE suits the NBA data, where outputs often make claims about
ADDITION              season data beyond the game. ADDITION suits the ToTTo Politics data, where
                      outputs tend to add plausible but unsupported details such as dates or names,
                      similar to the extrinsic hallucination in Figure 3.1. Chapter 4 uses
                      NOT- CHECKABLE, and Chapter 5 replaces it with ADDITION.

               Table 3.2: Distinguishing overlapping error categories in boundary cases.


3.3.2     Span marking and counting errors
For all error categories, the annotator marks the span of text that contains the error. A span may be
a single token, such as a number, or several tokens, such as a full name or a phrase. Each marked
span counts as one error.
Complex Mistakes
Unlike overlapping categories, where two error categories may appear similar in a boundary case,
complex mistakes arise when a single underlying factual error can be annotated in more than one
way. In such cases, the annotation that produces the fewest total errors is preferred. For example,

3.3. H UMAN E RROR A NNOTATION P ROTOCOL                                                                     62

given the sentence “Isaiah Thomas had 11 points and 3 rebounds”, where the statistics actually
belong to Gerald Green, two annotations are possible:

        “Isaiah Thomas had 11 points and 3 rebounds”            (one NAME error)
        “Isaiah Thomas had 11 points and 3 rebounds”            (two NUMBER errors)

The first annotation is preferred, as it records the mistake with fewer total errors. When two
annotations involve the same number of errors in NBA game summaries, the categories are
prioritised in the order NUMBER, NAME, WORD - OBJECTIVE, CONTEXT, WORD - SUBJECTIVE,
NOT- CHECKABLE, and OTHER5 . The rationale behind this priority order is that categories that can
be checked directly against the input are preferred over categories that need more judgement from
the annotator, which helps annotators label these cases consistently. NUMBER errors are ranked
first: when a sentence could be annotated either way, the player or team is treated as the subject of
the sentence, and the number (e.g., points, rebounds, or free throws) is marked as the error. NAME
errors follow, as names of players, teams, and venues can also be checked directly against the input.
WORD - OBJECTIVE errors come third, as they can also be checked against the data. CONTEXT and
WORD - SUBJECTIVE errors need more judgement, so they come fourth and fifth (see Section 3.3.3).
NOT- CHECKABLE is ranked sixth, as these claims cannot be verified against the input, and OTHER
is ranked last, as it is used only when no other category applies.
     A further rule distinguishes NUMBER from WORD errors: “a” or “an” is treated as a NUMBER
error when it refers to a countable quantity such as a point, block, or steal (for example, “a block”).
3.3.3     Differences with the original protocol
The protocol in this thesis differs from that of Thomson et al. (2023) in two ways: the evidence
used to check each claim (faithfulness to the input) and the error categories, which include new
categories and refined definitions of existing ones (category differences).
Faithfulness
A key difference from the original annotation protocol is the scope of evidence the annotators
used to validate generated summaries. Thomson et al. (2023) provide annotators with links to the
input data such as the main box-score data and game metadata, as well as additional resources
from basketball-reference6 , including team schedules and an online calendar. This is useful in
the basketball domain, where datasets such as RotoWire (Wiseman et al., 2017a) and SportSett
(Thomson et al., 2020a) pair game data with human-written summaries that may contain information
beyond the current game, such as a team’s recent form over the season or its record in recent games.
Models trained on these input-output pairs may generate similar claims even when they are not
directly supported by the box-score input data. For example, Thomson et al. (2020b) report the
following model output:

        The Wizards have now lost four straight, which is their longest losing streak of the
        season.

     These insights are valuable but cannot be verified from the box-score input alone, so Thomson
et al. (2023) allow annotators to check a limited set of evidence, including per-period scoring,
   5 The ToTTo-specific categories ( DATE - DIMENSION , ADDITION , and NON - ENGLISH ) are applied only in their

respective studies and are not included in this priority order.
   6 https://www.basketball-reference.com/

3.3. H UMAN E RROR A NNOTATION P ROTOCOL                                                            63

play-by-play data, the upcoming schedule, and the team’s previous four games; any claim requiring
information beyond this scope is marked NOT- CHECKABLE.
     This thesis adopts a narrower criterion and instead assesses faithfulness to the input, whether
each claim in the output is supported by the input data provided to the model. This is appropriate
for the tasks studied here, such as the highlighted cells of a ToTTo table or the events in NBA
play-by-play data.
     This distinction is particularly important for the NBA play-by-play data. Unlike previous
work (Puduppully et al., 2019; Rebuffel et al., 2020), the models in Chapter 6 are not fine-tuned on
the game data paired with human-written summaries; instead, they are prompt-engineered LLMs.
These models may still produce claims based on parametric knowledge or patterns learned during
pre-training, including information about previous games or season records. As this thesis assesses
faithfulness to the input, annotators do not verify such claims against additional basketball resources.
For example, a generated summary may say:

      The team has lost by single digits in all four games and is now 0–3 against Atlanta
      this season.

     This claim draws on season-level information that is absent from the given input data. Under
the protocol used in this thesis, the annotators mark it as NOT- CHECKABLE rather than verifying it
against real-world information.
Category differences
The annotation protocol adapts the category set across studies. For the ToTTo Politics domain
(Chapters 4 and 5), the protocol introduces the DATE - DIMENSION category to capture frequent
date, month, and year errors, and NON - ENGLISH to capture Unicode errors in the names of leaders,
places, and parties. In the input-quality study (Sundararajan et al., 2024), the protocol replaces
NOT- CHECKABLE with ADDITION . For NBA play-by-play summaries (Chapter 6), it splits the
WORD category into WORD - OBJECTIVE and WORD - SUBJECTIVE.
     The definition of CONTEXT also differs from Thomson et al. (2023) and is adapted to each
dataset. In the original protocol, a CONTEXT error is a statement that is literally true but likely to
mislead the reader. In the NBA studies, when a single word makes a statement misleading, that
word is marked as WORD - OBJECTIVE. For example:

      The game was marked by several key moments, includingWo a strong performance by
      LeBron James, who scored 32 points and dished out 10 assists.

The sentence is misleading because “key moments” refers to specific events in the game, whereas
James’s performance spans the whole game; the word “including” wrongly presents it as one of
those moments. The original protocol would mark this statement as CONTEXT, as it is literally true
but misleading, whereas the NBA studies mark “including” as WORD - OBJECTIVE (Section 6.3.3),
because such subtle errors were difficult for annotators to mark consistently as CONTEXT. This
change follows the boundary cases in earlier studies: in Chapter 4, the discussion between annotators
showed that the CONTEXT definition was easy to misinterpret and overlapped with NAME and
WORD (Section 4.5), and in Chapter 5, annotators agreed on the error span but often disagreed on
whether an error was a CONTEXT error (Table 5.7).

3.4. LLM- AS - A -J UDGE                                                                          64

3.3.4   Annotation Procedure
Annotators with domain knowledge relevant to each task carried out the annotation. Each annotator
receives the input and the generated output text, and marks each erroneous span of text. Annotators
do not see the reference text, so they assess faithfulness to the input rather than similarity to a
particular reference. For the NBA play-by-play summaries, annotators verify claims against the
play-by-play and box-score data of the current game, using basketball-reference7 . For the ToTTo
Politics outputs, annotators check claims against the highlighted table cells and their headers; and
the original table provides further context.
Reliability and Agreement. The author of this thesis acts as the primary annotator, whose anno-
tations form the basis of the reported error counts. To measure inter-annotator agreement, more
than one annotator independently annotates a subset of the data. This thesis reports Cohen’s κ
(Cohen, 1960) for pairwise agreement and Fleiss’ κ (Fleiss and Cohen, 1973) where more than two
annotators are involved, together with precision, recall, and F1 against the primary annotator.
Ethics. Volunteer annotators from the University of Aberdeen completed the ToTTo Politics an-
notations on a subset of outputs without compensation (Chapters 4 and 5). They marked errors
directly on the generated text in a Microsoft Word document and submitted it through a Microsoft
Form hosted on the university infrastructure. The University of Aberdeen Physical Sciences and
Engineering Ethics Board approved the NBA annotation study. The annotator who completed the
allocated task for the NBA play-by-play summaries received a GBP 30 Amazon gift card as fixed
compensation (Chapter 6). As stated in the ethics application, the NBA annotators were outside the
University of Aberdeen, so they received the documents in a zip file and returned them by email.
Chapter C gives the participant information sheets, consent forms, and example annotations for
both studies.

3.4     LLM-as-a-Judge
The manual protocol in Section 3.3 produces detailed error annotations, but human annotation
is costly to scale and time-consuming. Large language models increasingly serve as reference-
free evaluators for NLG, applying natural-language evaluation criteria and reasoning to produce
quality judgements (Liu et al., 2023). As a complement to the human evaluation, this thesis
also gives the same protocol and guidelines to large language models acting as judges, and tests
whether the models find the same error spans and categories as the human annotators. The judges
are from different model families than the models that generated the summaries, which reduces
self-preference bias (Section 2.3.3).

Meta-evaluation
To assess the reliability of the LLM judge, this thesis compares its annotations with the human
annotations produced using the protocol defined in Section 3.3.1. This meta-evaluation tests
whether the model can reproduce the error categories and spans that human annotators identify.
The comparison uses precision, recall, and F1 for both error spans and error categories, with
exact and partial span matches. Section 6.7 develops this LLM-as-a-judge evaluation on the NBA
play-by-play summaries from Chapter 6, and introduces box-score summaries with new human
  7 https://www.basketball-reference.com/

3.5. S UMMARY                                                                                     65

annotation to compare the judge’s reliability on the more complex play-by-play summaries and the
comparatively less complex box-score summaries.

3.5     Summary
This chapter defined factual accuracy as whether the facts in an output are grounded in the input,
drawing on the distinction between intrinsic and extrinsic hallucination (Maynez et al., 2020) to
understand the common errors produced by neural models. Reference-based automatic metrics
cannot measure this reliably, as a reference may be incorrect and there is more than one way to
describe the same data. To address this, the chapter developed a manual error-annotation protocol,
adapting the scheme of Thomson et al. (2023) across the ToTTo Politics and NBA (sports) domains.
The protocol marks each factual error at the span level and assigns it to a category, so evaluation
reports which facts are wrong rather than a single similarity score. It also extends to an LLM judge,
which complements human annotation with automatic evaluation.
      This methodology underpins the studies in the following chapters. Chapter 4 applies the
protocol to the ToTTo Politics error analysis, and Chapter 5 uses it to address input problems,
comparing error rates before and after fixing the input. Chapter 6 applies the protocol to the NBA
play-by-play summaries, and Section 6.7 develops the LLM-as-a-judge evaluation and compares its
reliability with human annotation.

Chapter 4


Analysing Factual Errors Missed by Automatic
Metrics

Chapter 3 presented examples of hallucinations in neural model output texts, as discussed in
previous literature. It showed that automatic metrics are insufficient for detecting these factual
errors and developed a manual error-annotation protocol that marks them at the span level. This
chapter applies the protocol to the Politics domain of ToTTo1 (Parikh et al., 2020), a table-to-text
dataset, and reports a manual error analysis of outputs from four models.
      This chapter reports a study conducted in 2022 and published at the second Generation,
Evaluation and Metrics (GEM) workshop (Sundararajan et al., 2022), so its models and reported
benchmark metrics reflect the state of the field in 2022. The T5 models studied in this chapter are
generally less capable than current LLMs. In 2026, data-to-text generation widely uses LLMs that
are prompted with natural language instructions rather than fine-tuned for the downstream task.
LLMs are also increasingly used as judges for automatic evaluation instead of reference-based
metrics. Nevertheless, current LLMs still make similar factual errors on complex input such as
NBA play-by-play logs, and most of the error categories identified in this chapter also apply to the
LLM outputs analysed in Chapter 6.
      This chapter contributes to RQ1 (Chapter 1) by applying the adapted error-annotation method-
ology and measuring its reliability through inter-annotator agreement. The error analysis of the
annotated outputs addresses the following three questions:

   1. How many of the annotated outputs contain factual errors, and how many outputs remain
       error-free?

   2. Which error categories occur most often in the annotated outputs?

   3. Which error patterns are shared by all four models, and which vary between them?

      Chapter 2 introduced the ToTTo dataset, while Section 4.1 provides more detail, explains why
this chapter focuses on the Politics subset, and reviews related work on ToTTo. Section 4.2 describes
the four models analysed in this study. Section 4.3 reports the automatic metric evaluation for the
full validation set and the Politics subset outputs. Section 4.4 presents the manual error analysis
and examines each error category in depth, and Section 4.5 reports inter-annotator agreement.
Section 4.6 discusses the main findings, answers the three questions and concludes the chapter.
  1 ToTTo is written without italics in this chapter and Chapter 5, where it is the only dataset discussed and Politics

marks the domain. The other chapters write ToTTo in italics.

4.1. T OTT O DATASET                                                                                        67

  Input table with metadata (highlighted cells in yellow):

  Page Title: List of ambassadors of the United States to Germany
  Section Title: Heads of the U.S. Embassy at Bonn (1955–1999)
  Name and Title                       Presentation of Credentials            Termination of Mission
  James B. Conant, Ambassador          May 14, 1955                           February 19, 1957
  David K. E. Bruce, Ambassador        April 17, 1957                         October 29, 1959
  Walter C. Dowling, Ambassador        December 3, 1959                       April 21, 1963
  George C. McGhee, Ambassador May 18, 1963                                   May 21, 1968

 Highlighted input in JSON form (shown for readability):
 {
   "page_title": "List of ambassadors of the United States to Germany",
   "section_title": "Heads of the U.S. Embassy at Bonn (1955–1999)",
   "Name and Title": "David K. E. Bruce, Ambassador",
   "Presentation of Credentials": "April 17, 1957",
   "Termination of Mission": "October 29, 1959"
 }
 Linearised input (what the model receives):
 <page_title> List of ambassadors of the United States to Germany </page_title> <section_title>
 Heads of the U.S. Embassy at Bonn (1955–1999) </section_title> <table> <cell> David K.
 E. Bruce, Ambassador <col_header> Name and Title </col_header> </cell> <cell> April 17,
 1957 <col_header> Presentation of Credentials </col_header> </cell> <cell> October 29, 1959
 <col_header> Termination of Mission </col_header> </cell> </table>
 Reference text:
 David K. E. Bruce served as the United States Ambassador to Germany from April 17, 1957 to
 October 29, 1959.

      Figure 4.1: A ToTTo input-output pair. The input table (top) includes metadata and the
      highlighted cells (in yellow). The highlighted input is shown as JSON for readability; the model
      receives it as linearised text (see Section 4.2). The reference text is faithful to the highlighted
      input.


4.1     ToTTo Dataset
ToTTo (Parikh et al., 2020) is an open-domain English table-to-text generation dataset, introduced
as a research benchmark to support the development of models and evaluation metrics. A subset
of cells from a Wikipedia table forms the input, paired with a relevant sentence from the same
Wikipedia page as the output. Crowdsourced annotators marked these relevant cells from the table
(highlighted in yellow), along with their corresponding row and column headers, and the table
metadata; Parikh et al. (2020) state that highlighting the relevant cells eliminates the need for the
content-selection subtask required in rule-based NLG systems. The crowdsourced annotators also
manually edited the paired sentence text, removing irrelevant content from the original Wikipedia
sentence to ensure that the training output text remains faithful to the highlighted cells. This
involved a sequence of edits, from the original text through deletion and decontextualisation to the
final text (Parikh et al., 2020).
      As shown in Figure 4.1, each input consists of the table metadata (page title, section title,

4.1. T OTT O DATASET                                                                                                   68

and section text when available) and the highlighted cells. Each highlighted cell is paired with its
column header. If the table has row headers, the highlighted cell’s row header is also included. The
output is text describing the highlighted cells, such as the reference text in Figure 4.1. The task is
to fine-tune neural models to generate this output text faithfully (see Section 4.2).
      ToTTo contains 83,141 unique Wikipedia tables, divided into three splits: i. a training set of
120,761 samples, ii. a validation set of 7,700 samples, and iii. a test set of 7,700 samples. The
validation and test splits are each categorised into overlap and non-overlap subsets. The overlap
subset contains header values already seen in training, while the non-overlap subset contains header
values not seen in training, increasing the generalisation challenge (Parikh et al., 2020). The
validation set has 3,784 overlap and 3,916 non-overlap samples. The test reference outputs are not
publicly available, so this study uses the validation set.
Complexity of ToTTo. Parikh et al. (2020) summarised different linguistic phenomena across 100
randomly chosen output sentences and found that 21% require reasoning, 13% require comparison
across rows, columns, or cells, and 12% require background information beyond the table.2
For these reasons, ToTTo was a challenging dataset in 2021–2022 and a good starting point for
understanding factual errors in neural model outputs.
Politics domain. ToTTo covers a diverse distribution of topics, with Sports (37.3%) and Countries
(16.0%) representing the largest topics, Performing Arts (5.7%), Politics (4.0%), Entertainment
(3.8%), Literature (3.8%), among others. The relatively small proportion of the Politics domain
makes manual annotation of each output feasible. This domain is particularly well-suited for
factual-error analysis because election data relies on precise names, vote counts, and dates; a single
incorrect token can alter the meaning and can be directly verified against the input table.
4.1.1     Related work on ToTTo
Parikh et al. (2020) evaluated baseline models3 using automatic metrics such as BLEU and PARENT,
and with a sentence-level human evaluation of faithfulness4 . The baselines were less faithful than
the reference, and Parikh et al. (2020) provided some examples of errors in the output sentences,
including hallucinated phrases, difficulty with rare topics, and mistakes in numerical reasoning over
table structures. These error examples motivated the human error-annotation protocol adapted in
this study, based on Thomson et al. (2023).
      At the time of this study, models fine-tuned on ToTTo (Kale and Rastogi, 2020; Su et al.,
2021; Wang et al., 2022) were evaluated predominantly with automatic metrics such as BLEU,
PARENT, and BLEURT, which the ToTTo leaderboard5 also used to rank them. This leaderboard
reflects the metric-based evaluation practice of that period; in 2026, LLM-as-a-Judge methods often
replace these metrics in automatic evaluation. Some studies reported human evaluation of these
models, which covered faithfulness and fluency on limited samples with binary (Parikh et al., 2020)
   2 The same analysis reports that 82% of outputs require reference to the page title, 19% to the section title, and 3% to

the section text (table description) (Parikh et al., 2020). As these three types relate to metadata use, they are excluded
from the reasoning complexity scope.
    3 The baselines included a BERT-to-BERT transformer model, with the encoder and decoder both initialised from

BERT (Rothe et al., 2020); a Seq2Seq LSTM model with attention and a copy mechanism (Pointer-Generator) (See
et al., 2017); and a Seq2Seq LSTM model with explicit content selection and planning (Puduppully et al., 2019).
    4 In addition to faithfulness, the ToTTo paper also assessed fluency and coverage. The point on coverage (omission) is

discussed in Section 4.6.
    5 https://github.com/google-research-datasets/totto#leaderboard

4.2. M ODELS                                                                                                        69

or Likert-scale ratings at the sentence level (Su et al., 2021) but did not assess fine-grained errors
by category within the ToTTo dataset. This chapter addresses this gap for the Politics domain by
annotating every output and assigning each error to a category at the span level.

4.2      Models
This study uses the Text-to-Text Transfer Transformer (T5) model (Raffel et al., 2020), an encoder-
decoder transformer that treats every task as text-to-text generation: the encoder receives the input
text and the decoder generates output text. T5 is pre-trained on the Colossal Clean Crawled Corpus
(C4), and this study fine-tunes it on the ToTTo dataset. This chapter analyses the outputs of four
models: M1, a T5-base model fine-tuned by the author, and the outputs of three leading T5 models
released by the GEM Benchmark (GM2, GM3, and GM4). These three benchmark model outputs
are publicly available6 and were used as released, with no modification during error annotation.
Model inclusion criteria. T5 was selected as the state-of-the-art model on ToTTo at the time of
this study (Kale and Rastogi, 2020). It is also open-source, so the model (M1) can be retrained and
improved based on the findings of the error analysis. The GEM model outputs (GM2–GM4) were
included to compare three sizes of the same model family.
      At the time of this study, fine-tuning all layers of pretrained models such as T5 and BART
was the standard approach on ToTTo (Raffel et al., 2020; Lewis et al., 2020). Li and Liang (2021)
proposed prefix tuning, a lightweight alternative to fine-tuning, which keeps all model weights
unchanged (frozen) and learns a small set of task-specific vectors (a prefix) at every layer of the
model; the model treats these vectors as virtual tokens that do not correspond to real words. Prompt
tuning simplified this approach by adding the learned vectors only at the input (Lester et al., 2021).7
Lester et al. (2021) found that prompt tuning “closes the gap” with full fine-tuning when T5 models
exceed billions of parameters.
      The T5 models in this chapter have at most 770 million parameters (far smaller than current
LLMs), a size at which Lester et al. (2021) found prompt tuning still performed below full fine-
tuning on the SuperGLUE language understanding benchmark, which does not include ToTTo. For
these reasons, this study fine-tunes all layers of T5 for M1, consistent with other work on ToTTo at
the time (Kale and Rastogi, 2020; Wang et al., 2022).
Fine-tuned model (M1). The author fine-tuned M1 from a T5-base model with 220 million
parameters, following the approach of Kale and Rastogi (2020). The encoder maximum length is
512 tokens, to align with the limit of the pre-trained models. M1 was fine-tuned with a constant
learning rate of 0.0001, a decoder maximum length of 128 tokens, and a batch size of 2, and
generates outputs with a beam size of 10. It was trained on a commodity server with a GeForce RTX
2080 Ti (11GB memory) in single-precision floating-point format (FP32). It took approximately
seven days to fine-tune this model for 180,800 training steps.
GEM Benchmark model outputs. The error analysis also uses the released outputs from three
GEM Benchmark (Gehrmann et al., 2021a) models, based on t5-small (GM2), t5-base (GM3) and
    6 The outputs are available from the GEM benchmark resources (Outputs and Scores): https://gem-benchmark.

com/resources
    7 Prompting gives the model a written natural language instruction (a hard prompt). Prefix and prompt tuning instead

learn the prompt during training (a soft prompt), which cannot be read as text. In all three approaches, the model’s own
weights stay unchanged; prefix and prompt tuning learn only the added prefix or prompt vectors. Chapter 5 discusses
prompt tuning, and Chapters 5 and 6 use hard prompts with LLMs.

4.3. M ETRIC BASED E VALUATION                                                                                         70


                         Overall                             Overlap                           Non-Overlap
 Model       BLEU PARENT BLEURT BLEU PARENT BLEURT BLEU PARENT BLEURT
 M1          45.9       56.49        0.1539       53.2       61.04       0.2705        38.4      52.10        0.0412
 GM2         43.7       54.46        0.1203       51.0       58.43       0.2376        36.6      50.63        0.0070
 GM3         46.2       56.20        0.1651       54.0       60.33       0.2773        38.7      52.20        0.0566
 GM4         44.7       55.28        0.1434       52.5       59.73       0.2591        37.2      50.97        0.0316
                                    (a) Full ToTTo validation set (7,700 samples).

                   Overall            Overlap          Non-Overlap
 Model       BLEU PARENT BLEURT BLEU PARENT BLEURT BLEU PARENT BLEURT
 M1          49.5       59.67        0.1370       55.0       63.12       0.2130        41.7      55.08        0.0362
 GM2         48.0       57.80        0.1530       53.0       60.77       0.2372        41.0      53.17        0.0413
 GM3         49.9       57.80        0.1518       55.9       61.16       0.2334        41.3      53.33        0.0435
 GM4         49.6       57.39        0.1635       54.6       60.94       0.2416        42.7      52.67        0.0598
                                          (b) Politics domain (754 samples).

      Table 4.1: Standard metric scores (BLEU, PARENT, BLEURT) for the four models, on (a)
      the full validation set and (b) the Politics domain, split into overall, overlap, and non-overlap
      samples. M1 is the T5-base model fine-tuned by the author; GM2, GM3, and GM4 are the GEM
      T5-small, T5-base, and T5-large outputs. Best score in each column is in bold; higher is better.


t5-large (GM4). These models differ in size: GM2:t5-small has 60 million parameters, GM3:t5-
base has 220 million parameters, and GM4:t5-large has 770 million parameters8 . The fine-tuning
and configuration details of these three models are unknown. The configuration of M1 is fully
known, so the error analysis can guide targeted improvements to M1.
Linearised text representation of the input. As part of the pre-processing, the metadata and the
highlighted cells with their headers are converted into a linearised text representation, as shown
in Figure 4.1. The figure also shows the highlighted input in JSON form for readability only;
the model receives the linearised text. The reference text (output) is already in text format. The
pre-trained transformer models used in this study are trained on input-output pairs in text-to-text
format, so the linearised input and its reference text are used for all 120,761 samples in the training
set. The validation inputs are linearised in the same way to generate the output text.

4.3      Metric Based Evaluation
The best practice for evaluation is to combine metrics from at least two different categories
(Gehrmann et al., 2021b). This study scores the four model outputs with several metric types.
Lexical metrics such as BLEU (Papineni et al., 2002), ROUGE-2 (Ganesan, 2015), and METEOR
(Banerjee and Lavie, 2005) measure surface-level similarity through n-gram overlap with the
reference; semantic metrics compare output and reference by meaning: BERTScore (Zhang et al.,
2019) uses contextual embeddings, and the learned metric BLEURT (Sellam et al., 2020) is trained
on human ratings to predict human judgements. The input-based metric, PARENT (Dhingra et al.,
2019b), designed for table-to-text, scores the output against both the reference and the input table.
   8 Raffel et al. (2020) named the T5 sizes, t5-small, t5-base, and t5-large, and their largest T5 variant has 11 billion

parameters. These names describe size relative to other T5 variants, not to current LLMs.

4.4. R ESULTS                                                                                                   71

                       Overall                           Overlap                         Non-Overlap
 Model     BERT-     METEOR ROUGE2 BERT-                METEOR ROUGE2 BERT-               METEOR ROUGE2
           Score                   Score                              Score
 M1        0.9330     0.6145       0.4713     0.9418     0.6697       0.5398    0.9246     0.5611       0.405
 GM2       0.9295     0.5972       0.4562     0.938      0.6488       0.5187    0.9212     0.5474      0.3956
 GM3       0.9332     0.6189       0.4767     0.9415     0.6707       0.5433    0.9252     0.5688      0.4123
 GM4       0.9318     0.6151       0.4674     0.9404     0.6689       0.5359    0.9234     0.5631      0.4012

                                     (a) Full validation set (7,700 samples).

                       Overall                           Overlap                         Non-Overlap
 Model     BERT-     METEOR ROUGE2 BERT-                METEOR ROUGE2 BERT-               METEOR ROUGE2
           Score                   Score                              Score
 M1        0.9364     0.6295       0.4841     0.9434     0.6672       0.5269    0.9280     0.5793      0.4272
 GM2       0.9361     0.6162       0.4669     0.9428      0.648       0.5055    0.9272     0.5739      0.4168
 GM3       0.9372     0.6304       0.4858     0.9445     0.6704       0.5298    0.9275     0.5774      0.4276
 GM4       0.9369     0.6293       0.4758     0.9435     0.6650       0.5135    0.9283     0.5820      0.4267

                                       (b) Politics domain (754 samples).

      Table 4.2: Additional metric scores (BERTScore, METEOR, ROUGE-2) for the four
      models, on (a) the full ToTTo validation set and (b) the Politics domain, split into overall, overlap,
      and non-overlap samples. BERTScore is from Zhang et al. (2019); METEOR and ROUGE-2 are
      from the Hugging Face datasets library. Best score in each column is in bold; higher is better.


      Table 4.1 reports the three standard ToTTo leaderboard metrics, BLEU, PARENT, and
BLEURT for the full validation set (7,700 samples) and the Politics domain (754 samples). This
study also computes three additional metrics, BERTScore, METEOR, and ROUGE-2 (Table 4.2).
On the full validation set, GM3 scores highest on BLEU, BLEURT, BERTScore, METEOR, and
ROUGE-2, while M1 scores highest on PARENT. On the Politics domain overall, GM3 leads
on BLEU, BERTScore, METEOR, and ROUGE-2, GM4 on BLEURT, and M1 on PARENT.
Across the Politics subsets, GM3 leads on most metrics for the overlap samples and GM4 for the
challenging non-overlap samples, while M1 leads on PARENT in both.
      Metric-based evaluation reveals very little about the factual accuracy of these outputs. On the
Politics domain, the four models score within a narrow range on every metric, and none of these
metrics measure faithfulness to the input directly. The lexical and semantic metrics compare the
output with the reference text, so an output that repeats part of the reference wording scores well
even if it misstates a fact from the table. PARENT matches the output against the input table and
the reference, but produces a single overall score based on n-gram overlap. As a result, the scores
cannot show which facts are wrong or what kind of error occurs. The next section reports a manual
error analysis of the Politics outputs across eight error categories, which uncovers the error patterns
these scores do not capture.

4.4      Results
Following the annotation guidelines defined in section 3.3, Table 4.3 presents the results of the
manual error analysis for all four models on a subset of 754 samples from the Politics domain of
the ToTTo validation set.
      Table 4.3a shows the sample-level counts:

4.4. R ESULTS                                                                                                           72


                                                M1                GM2                  GM3          GM4
          Category
                                           Count      %      Count          %    Count       %    Count    %
          NO ERROR                           346      46        355         47    371        49    387     51
          OMISSIONS                          244      32        218         29    240        32    232     31
          META-DATA ISSUES*                   46       6         43         6         40      5    37       5
          ERRORS ANNOTATED                   118      16        138         18    103        14    98      13

          TOTAL SAMPLES                         754               754                  754           754

(a) Sample-level counts. Meta-data issues* arise either (i) when a required cell is not passed as input, or (ii) when
irrelevant (non-highlighted) cells are passed as input for some complex table structures.


                            Category                       M1         GM2        GM3       GM4
                            WORD                           63         74         49          47
                            NAME                           14         23         24          10
                            DATE-DIMENSION                 12         15          9          0
                            NUMBER                         10          7         12          10
                            OTHER                          10         11          6          6
                            CONTEXT                         8         10          3          5
                            NOT-CHECKABLE                   2          3          2          3
                            NON-ENGLISH                    20         19         19          22

                            TOTAL ERRORS                   139        162        124       103

(b) Individual error counts by category, from the Errors Annotated row of Table 4.3a. A single sample can contain
more than one error, so the total error count here exceeds the number of error-annotated samples in Table 4.3a.

      Table 4.3: Manual error analysis of four model outputs on the Politics domain of ToTTo
      (754 samples each). M1 is the fine-tuned t5-base model; GM2, GM3, and GM4 are the GEM
      benchmark t5-small, t5-base, and t5-large outputs.


     • NO ERROR: Between 46% and 51% of the outputs contain no factual errors across the four
       models.

     • OMISSIONS: Omissions occur in 29% to 32% of the outputs. Initial observations suggest
       that, in simpler tables, these outputs most often omit information from the section title and
       sometimes from the page title. In longer tables with several entities, they also omit some of
       the highlighted cell values. This analysis does not further examine these outputs in Table 4.3b,
       as this thesis excludes omissions from the error annotation due to the difficulty of applying
       reliable annotation criteria to omissions. When an output contains both an omission and a
       factual error, the analysis prioritises the factual error and counts the output only under the
       Errors Annotated category.

     • META-DATA ISSUES: The initial analysis identified input-related metadata issues in 5% to
       6% of the samples. In some cases, the highlighted cells did not match the reference; in others
       the input included irrelevant cells. The analysis excludes these samples from the individual
       error annotations in Table 4.3b. Chapter 5 examines these cases in more detail and refines
       their classification as part of the input-quality analysis.

4.4. R ESULTS                                                                                      73

    • ERRORS ANNOTATED: Between 13% and 18% of the outputs contain factual errors that
        fall within the eight error categories shown in Table 4.3b. These errors form the main focus
        of the analysis in this study.

     Table 4.3b identifies eight error categories across the four models, which the following
subsections examine in detail with examples. For readability, each annotated error span is marked
with the superscript corresponding to its error category, for example, W for WORD, N for NAME,
U for NUMBER, and so on. Correct tokens in the reference text or in an error-free generated output
are marked with the superscript R (e.g., right-tokenR ) and shown in green.
4.4.1     WORD errors
WORD errors remain the dominant error category for all four models, with 74 errors in GM2 and
63 in M1, compared with 49 in GM3 and 47 in GM4. These errors can be classified into three
sub-groups, which are presented below:

    • Verb errors, such as ‘defeated’ for ‘succeeded’, ‘won’ for ‘lost’, ‘elected’ for ‘contested’,
        and ‘appointed’ for ‘nominated’,among others.

    • Preposition errors, involving words such as ‘from’, ‘with’, ‘by’, ‘to’, ‘until’ among others.

    • Politics-specific word errors, such as interpreting swing, which represents the change in
        vote percentage from a previous election, as the candidate’s actual vote percentage.


Page Title: List of heads of state of Trinidad and           Generated output and reference
Tobago
Section Title: President of Trinidad and Tobago              M1, GM2, GM3, and GM4: Noor
                                                             Hassanali (1918 – 2006) was the
No President              Took       Left       Elected
                                                             President of Trinidad and Tobago
      (Birth–Death)       Office     Office
                                                             fromW 1987 toW 1992.
 2 Noor Hassanali         20         17         1987,
      (1918 – 2006)       March      March 1992              Reference: Noor Hassanali was
                         1987        1997                    re-electedR as the president in 1992.

            Figure 4.2: Example of the same WORD error observed across all four models.

     In Figure 4.2, the WORD errors ‘from’ and ‘to’ arise because the table places both years (1987
and 1992) in a single field. These values indicate that the same person was elected in 1987 and
re-elected in 1992, rather than marking the start and end of a time period. However, the header
‘Elected’ does not explicitly distinguish the two values as separate election terms. This lack of an
explicit structural cue may make the intended relation between the years less clear to the model.
The cell is also non-atomic, i.e., a single field contains more than one value. This analysis relates
such cases to First Normal Form (1NF), which requires each field to contain a single atomic value.
Non-atomic values in highlighted cells were a recurring pattern in this analysis, as discussed further
in Section 4.6. In addition, the input does not explicitly provide the semantic relation to generate
‘re-elected’, which appears in the reference.
     In Figure 4.3, all four models also produced the WORD error, ‘longest-lived’. The distinction
between longest-lived and the correct term shortest-lived requires reasoning beyond the highlighted

4.4. R ESULTS                                                                                        74


Page Title: List of Japanese prime ministers by               Generated output and reference
longevity                                                     M1: Sanj SanetomiNE was the
Section Title: Longevity of Japanese prime ministers          longest-livedW prime minister in Japan
No    Prime        Total time      Date of     Lifespan       at 53 years, 352 days.
      Minister     in Office       Death                      Reference: The shortest-livedR Prime
3     Sanetomi     60 days         28 Feb      53 years,      Minister was Sanetomi Sanjō, who
      Sanjō                       1891        352 days       died at the age of 53 years and 352
                                                              days.

     Figure 4.3: Input table with highlighted cells, generated output, and reference. It shows the
     same WORD error observed across all four models.


Page Title: Dan Maffei
Section Title: Electoral history

Party      Candidate                    Votes       %       ±
Republican Ann Marie Buerkle            104,374     50.2    +8.0
Democratic Dan Maffei                   103,807     49.8    -4.7
 Majority                               567         0.4     -10.4
 Turnout                                208,181     100     +23.4

Generated outputs and reference
GM3: Maffei defeatedW Republican Ann Marie Buerkle by a margin of 567 votes, a differ-
enceW of 208,181 votes.
GM4: Maffei lost toR Republican Ann Marie Buerkle by a 567-vote margin with 103,807
votes out ofR 208,181 votes castR .
Reference: Republican Ann Marie Buerkle defeated Maffei with a 567-vote majority of
over 200,000 ballots cast.

     Figure 4.4: Example of WORD errors observed in three of the four models. GM4 does not
     make this error.


cells. The highlighted input includes only the prime minister and lifespan, while other useful
information in the table, such as the total time in office (60 days) is not highlighted. This makes
shortest-lived difficult to generate. The input metadata provides the term ‘longevity’ in the section
title, which may have led all four models to generalise it to ‘longest-lived’. The output also contains
the NON-ENGLISH error Sanj Sanetomi, which occurs consistently across all four T5-based
models. This error does not occur in the BART outputs in Chapter 5, suggesting that it may be
related to differences in tokenisation or model vocabulary.
     In Figure 4.4, all models except GM4 failed to generate the correct winner and loser relation
from vote counts. GM3 incorrectly states that Maffei defeated Buerkle and also uses difference
to describe the turnout value of 208,181. The highlighted input provides the vote counts for both
candidates and the majority, but does not explicitly state which candidate won. This requires the
models to perform arithmetic operations on the vote counts, a type of numerical reasoning that
neural generation models can struggle with, as discussed in Section 2.2.1. GM4 succeeds in this
example: it generates lost to and correctly relates the numerical values to the election outcome. One
possible reason is that the GEM t5-large model may benefit from its larger number of parameters

4.4. R ESULTS                                                                                        75


Page Title: Members of the Australian House of              GM3: Hughes Labor MHAN Les
Representatives                                             Johnson served until 1984 and Robert
Section Title: None                                         Tickner served from 1984 to 1996.
Member       Party    Electorate State Term in              Reference: The Labor member for
                                       Office               Hughes (NSW), Les Johnson in 1984
Hon Les      Labor    Hughes     NSW 1955–1966,             was replaced by Labor candidate Robert
Johnson                                1969–1984            Tickner as Member of the Australian
Robert       Labor    Hughes     NSW 1984–1996              House of RepresentativesR .
Tickner

             Figure 4.5: Example of a NAME error observed in three of the four models.



Page Title: Canterbury, New Zealand                      M1: The National MPs for Canterbury are
Section Title: None                                      Amy Adams for Selwyn and Jacqui Dean
Members of Parliament for Canterbury                     for Waitaki and RangitataN .
Electorate Established MP            Party               GM4: National’s Amy Adams of SelwynR
Rangitata 2008           Andrew      National            and Jacqui Dean of WaitakiR were the
                         Falloon                         MPs for Canterbury.
Selwyn       2008        Amy Adams National              Reference: Rangitata and Selwyn are held
Waitaki      2008        Jacqui Dean National            by National MP’s where Selwyn is
                                                         represented by Amy AdamsR while
                                                         Waitaki is represented by Jacqui DeanR .

             Figure 4.6: Example of NAME errors observed in three of the four models.



and the knowledge learned during pre-training for this reasoning, although this study cannot confirm
this possibility.

4.4.2    NAME errors
As presented in Table 4.3b, NAME errors are slightly more frequent in the Benchmark models
(GM2 and GM3) than in M1.
     In Figure 4.5, three of the four models produce the same NAME error, MHA. The input
mentions Les Johnson and Robert Tickner as members of the Australian House of Representatives,
but M1, GM2, and GM3 generate MHA, which refers to Member of the House of Assembly.
Although the correct title is available in the metadata, these three models replace it with an incorrect
political entity, which is classified as a NAME error.
     Figure 4.6 shows another NAME error pattern when the highlighted input contains multiple
MP and electorate names. The highlighted cells associate Amy Adams with Selwyn and Jacqui
Dean with Waitaki. M1 preserves these two associations but also includes incorrect electorate
Rangitata in the output. One possible reason is that Andrew Fallon, the MP for Rangitata, is not
highlighted and is not passed as part of the input. Other two models (GM2, and GM3) also produce
similar NAME errors. However, GM4 (t5-large) preserves the correct MP–electorate associations
in its output.

4.4. R ESULTS                                                                                     76


                                                            GM3: The result was a victory for the
Page Title: 1901 Bulgarian parliamentary election
                                                            Progressive Liberal Party, which won
Section Title: Results
                                                            58,860U of the 164 seats.
Party                   Votes     %      Seats ±
People’s Party          66,910 22.8 29           +27        Reference: Despite receiving the third
                                                            highest number of votes, the
People’s Liberal Party  65,680 22.4 24           +5
                                                            Progressive Liberal Party emerged as
Progressive Liberal     58,860 20.1 40           +32
                                                            the largest party in the 1901 Bulgarian
Party
                                                            parliamentary election with 40R of the
Total                   344,787 100 164          -5
                                                            164 seats.

             Figure 4.7: Example of a NUMBER error observed across all four models.


Page Title: 2010 Wellington City mayoral election
Section Title: Result
2010 Wellington City mayoral election
Candidate                        Count-1 Count-2 Count-3 Count-4 Count-5
Celia Wade-Brown                  18,560      18,675 19,002     21,422     24,881
Kerry Prendergast (incumbent)     21,809      21,863 22,021     22,899     24,705
Generated outputs and reference
GM3: Wade-Brown won the 2010 Wellington City mayoral election by a margin of 1,354U
votes.
Reference: Celia Wade-Brown won the 2010 Wellington City mayoral election in the final
round of the vote count by 24,881 to 24,705R .

                     Figure 4.8: Example of NUMBER error observed in GM3.


4.4.3   NUMBER errors
NUMBER is also a common error made by all models. In Figure 4.7, the models incorrectly relate
the number of votes to the number of seats. For example, GM3 states that the Progressive Liberal
Party won 58,860 of the 164 seats; however, 58,860 is the party’s vote count, while 40 is its number
of seats. One possible reason is that the highlighted input provides the party’s 58,860 votes and the
total of 164 seats, but does not provide the total number of votes. Without the total-vote details,
the model may have incorrectly combined 58,860 with 164 and generated 58,860 of the 164 seats
without performing the required numerical reasoning.
     In Figure 4.8, the models make NUMBER errors when they need to compare vote counts
across multiple rounds. GM3 generates an unsupported margin of 1,354 votes, while the other three
models also produced similar NUMBER and/or WORD errors. The highlighted input provides only
the Count-5 values for the two candidates and one candidate name. Without including the preceding
count values from other columns and the other candidate name, the models do not have sufficient
context to interpret these numbers correctly. These additional column values could provide clearer
cues for reasoning over the Count-5 result.
     In Figure 4.9, GM3 and GM4 generate incorrect percentage margins of 2.94% and 17.13%
respectively. The input provides Donald Trump with 47.50% of the vote and Hillary Clinton
with 47.27%, but does not provide a margin value. The correct difference between the two vote
percentages is only 0.23%. This type of unsupported margin calculation occurs repeatedly in the

4.4. R ESULTS                                                                                    77


Page Title: 2016 United States presidential election in Michigan
Section Title: Results
2016 United States presidential election in Michigan
Party           Candidate             Running         Votes      %     Electoral votes
                                      mate
Republican      Donald Trump          Mike Pence 2,279,543 47.50% 16
Democratic      Hillary Clinton       Tim Kaine       2,268,839 47.27% 0
Generated outputs and reference
GM3: Donald Trump won the 2016 United States presidential election in Michigan with
47.50% of the vote to Hillary Clinton’s 47.27%, a margin of 2.94%U .
GM4: Trump won the state of Michigan with 47.50% of the vote to Clinton’s 47.27%, a
margin of 17.13%U .
M1: In the 2016 United States presidential election in Michigan, Trump took 47.50 percent of
the vote over Hillary Clinton’s 47.27%R .
Reference: The 2016 United States presidential election in Michigan was won by Donald
Trump with 47.50% of the total votes over Hillary Clinton’s 47.27%R .

              Figure 4.9: Example of NUMBER errors observed in two GEM models.



GEM Benchmark models, where the models attempt to derive a numerical relation that the input
does not state explicitly. M1 avoids this NUMBER error and uses the two percentages directly in
its output.


Page Title: 67th United States Congress
Section Title: Senate
Senator         Reason for Vacancy                      Successor       Date of Successor’s
                                                                        Installation
Philander C. Died October 12, 1921. Successor           William E.      October 24, 1921
Knox (R)     was appointed.                             Crow (R)
William E.   Died August 2, 1922. Successor was         David A.        August 8, 1922
Crow (R)     appointed and subsequently elected.        Reed (R)
Generated output
M1: Philander C. Knox (R) served as senator until October 12, 1921 which was later served by
William E. Crow, Jr. from October 24, 1922D to August 2, 1923D and later succeeded by David
A. Reed, R, from August 8, 1932D .

     Figure 4.10: Example of DATE-DIMENSION errors observed in M1. Reference output is not
     shown here for readability.



4.4.4    DATE-DIMENSION errors

This error type is more common in M1 and GM2. In Figure 4.10, M1 generates incorrect years for
all three dates, even though the highlighted input gives the correct dates, October 24, 1921, August
2, 1922, and August 8, 1922. M1 changes the years to 1922, 1923, and 1932. None of the three
GEM Benchmark models produce DATE-DIMENSION errors in this example.

4.4. R ESULTS                                                                                            78


Page Title: Liberal Democratic Party (Serbia)
Section Title: Parliamentary elections
Year Popular vote % of popular vote # of seats                   Seat change       Coalitions
2007 214,262            5.31%                 6 / 250            6                 With GSS-SDU-
                                                                                   LSV-DHSS
Generated outputs and reference
M1: In the 2007 parliamentary election, the Liberal Democratic Party (Serbia) with
GSSSDULSVDHSSO won 5.31% of the vote.
GM3 and GM4:
In the 2007 parliamentary elections, the Liberal Democratic Party wonW 5.31% of the vote.
Reference: The LDP’s first electoral performance was during the 2007 Serbian parliamentary
election, where the LDP ran in a coalition together with the Civic Alliance of Serbia, the
Social Democratic Union and the League of Social Democrats of VojvodinaR which
collectively receivedR 5.31% of the popular vote.

          Figure 4.11: Example of OTHER and WORD errors observed across the models.


Page Title: List of Governors of Guam
Section Title: Elected governors (1971–present)
Governor        Served              Party       Elected Previous Office                    Lieutenant
                                                                                           Governor
Joseph F.     January 3, 1987 – Republican 1986,                  Lieutenant               Frank F.
Ada (1943–)   January 2, 1995              1990                   Governor of Guam         Blas
Generated outputs and reference
GM3 and GM4: Joseph F. Ada served as Governor of Guam from 1987 to 1995 and as
Lieutenant Governor from 1986 to 1990 under Governor Frank F. BlasC .
Reference: Blas served as the Lieutenant Governor of GuamR from 1987 until 1995 for two
consecutive terms under Governor Joseph Franklin AdaR .

     Figure 4.12: Example of a CONTEXT error observed across all four models. Joseph F.
     Ada was elected for two consecutive terms, in 1986 and 1990, , with Frank F. Blas serving as
     Lieutenant Governor. All four models reverse or misrepresent these roles in the generated output.


4.4.5   OTHER, CONTEXT, NOT-CHECKABLE, and NON-ENGLISH errors
The remaining error categories occur less frequently across the four models. Figure 4.11 shows
an OTHER error together with a WORD error. M1 generates the uninterpretable span GSSS-
DULSVDHSS, which does not correspond to any entity or relation in the input and is classified as
OTHER. GM3 and GM4 instead generate the WORD error won, whereas the reference describes
the party as participating in a coalition.
     In Figure 4.12, all four models produce a CONTEXT error by combining correct entities and
facts from the input in the wrong relation. The input identifies Joseph F. Ada as Governor of Guam
and Frank F. Blas as Lieutenant Governor. However, the generated output reverses these roles
and states that Ada served as Lieutenant Governor under Blas. During annotation, this example
also showed overlap with NAME and WORD errors, as one annotator marked the incorrect names
and role terms separately. However, the final annotation treats it as a CONTEXT error because
the individual entities and terms are present in the input; the factual error arises from the way

4.5. AGREEMENT BETWEEN ANNOTATORS                                                                  79

the models combine and relate them. This example, together with similar cases, highlights the
overlap between CONTEXT and the other error categories, which motivated further refinement in
Chapter 5.
      As discussed in the WORD error analysis, non-atomic fields also occur in Figure 4.12. The
table contains multiple names and date values within individual fields, which may make the relations
between the entities and dates more difficult for the model to interpret.

Page Title: 1998 United States Senate elections
Section Title: Elections leading to the next Congress
Democratic (4) Republican (5)
State      Incumbent
           Senator        Party         Results            Candidates
Georgia Paul              Republican Incumbent             Paul Coverdell (Republican) 52.3%
           Coverdel                     re-elected.        Michael Coles (Democratic) 45.3%
                                                           Bertil Armin Loftman (Libertarian)
                                                           2.5%
Generated outputs and reference
M1 and GM3: Incumbent Republican Paul Coverdell won re-election to a second termX in
Georgia.
Reference: In Georgia, Incumbent Republican Senator Paul Coverdell defeated Michael
Coles in the 1998 United States Senate electionsR .

           Figure 4.13: Example of NOT-CHECKABLE errors observed in M1 and GM3.


      In Figure 4.13, M1 and GM3 generate the phrase second term. The input states that Paul
Coverdell was re-elected but does not specify how many terms he had served. The claim second
term cannot be verified from the provided input and is classified as NOT-CHECKABLE.
      NON-ENGLISH errors mainly occur when the T5-based models alter or omit characters in
non-English names. As discussed in the WORD-error examples (Figure 4.3), Sanetomi Sanjō
becomes Sanj Sanetomi across all four models. T5 models use a SentencePiece vocabulary of
32,000 wordpieces, trained mainly on English C4 text with smaller portions of German, French,
and Romanian, so the model can only process this fixed set of languages (Raffel et al., 2020).
Characters outside these languages, such as the ō in Sanjō, are likely to be poorly represented,
which may explain why all four T5 models alter such names.

4.5     Agreement between annotators
The first annotator, the author of this thesis, annotated the outputs of the four models for all 754
samples, a total of 3,016 generated outputs. To assess the reliability of the annotation, a second
annotator independently annotated a random sample of 80 inputs for the four models (about 10%),
a total of 320 outputs. The second annotator has expertise in error annotation for data-to-text
evaluation and developed the protocol that this study adapts (Thomson and Reiter, 2020).
      The second annotator received a Word document containing screenshots of the input tables
and their highlighted cells, together with the corresponding outputs from M1 to GM4 (Section C.1).
The document excluded the reference text from the ToTTo dataset so that the annotator evaluated
faithfulness directly against the underlying table rather than being guided by the reference text. The

4.6. D ISCUSSION AND C ONCLUSION                                                                         80


 Category            Both agree: error     Both agree: no error      A1-error     A2-error    Cohen’s κ
 WORD                        25                      245                 7            6           0.77
 NAME                         7                      245                 0            4           0.77
 DATE-DIMEN                   4                      245                 0            0            1
 NUMBER                       8                      245                 0            0            1
 OTHER                        2                      245                 0            0            1
 CONTEXT                      3                      245                 0            1           0.80
 NOT-CHECK                    2                      245                 0            4           0.49
 NON-ENG                      7                      245                 0            0            1

 TOTAL                       58                      245                  7          15           0.79

      Table 4.4: Agreement between the two annotators across error categories, measured using
      Cohen’s κ. Both agree: error counts errors marked by both annotators, and A1-error and
      A2-error count errors marked by only the first or only the second annotator. These columns count
      errors, and one output can contain more than one error. Both agree: no error is the number of
      outputs in which neither annotator marked any error (245), which is the same for every row.


annotator marked each error with the corresponding category and provided remarks or corrections
wherever possible. The second annotator completed the annotation of the 320 generated outputs
in approximately 5 hours and participated voluntarily. The annotator received clear annotation
guidelines and information about the purpose of the task and how the annotations would be used in
this research.
      The reported agreement reflects the independent annotations before any discussion, so Ta-
ble 4.4 includes all disagreements. After the annotation, the two annotators discussed these
disagreements. The discussion highlighted that annotators in general could misinterpret the original
CONTEXT definition, ‘phrases that are misleading from the given input’ and that it might over-
lap with the NAME and WORD categories. This informed a narrower CONTEXT definition in
Chapter 5.
      Table 4.4 presents the agreement between the first annotator (A1) and the second annotator
(A2) for each error category. DATE-DIMENSION, NUMBER, OTHER, and NON-ENGLISH
show complete agreement (κ = 1.00). WORD, the most dominant error category, and NAME both
show high agreement, with a κ of 0.77, while CONTEXT has a κ of 0.80. NOT-CHECKABLE has
the lowest agreement (κ = 0.49); this category contains relatively few errors, so a small number
of disagreements can have a large effect on the resulting κ value. The overall Cohen’s κ is 0.79,
indicating substantial agreement between the two annotators. These agreement results support the
reliability of the annotation protocol for the error analysis presented in this chapter.

4.6     Discussion and Conclusion
The manual error analysis answers the three questions raised at the start of the chapter:

   1. Human evaluation shows that between 13% and 18% of the annotated outputs contain factual
       errors, and 46% to 51% are error-free. Another 29% to 32% contain omissions, which are
       beyond the scope of this thesis. The sentence-level human evaluations of faithfulness in
       earlier ToTTo work rate each output as a whole, on a binary or Likert scale (Section 4.1.1),

4.6. D ISCUSSION AND C ONCLUSION                                                                     81

      and cannot show which facts are wrong. The span-level annotation in this chapter instead
      marks each factual error separately, which makes it possible to count errors by category and
      identify the error patterns common across models.

   2. WORD is the most common error category across all four models, accounting for about 40%
      to 46% of each model’s errors, mostly incorrect verbs and prepositions. NAME, NUMBER,
      and NON-ENGLISH are the next most frequent categories. DATE-DIMENSION, OTHER,
      CONTEXT and NOT-CHECKABLE errors occur less frequently.

   3. WORD errors lead in every model (47 to 74 errors). NUMBER errors (7 to 12) and NON-
      ENGLISH errors (19 to 22) remain consistent across models, and the NON-ENGLISH errors
      likely arise because all four models share the T5 SentencePiece vocabulary (Section 4.4).
      NAME errors (10 to 24) and DATE-DIMENSION errors (0 to 15) vary more between models.

     The differences between models in Table 4.3 were not tested for statistical significance and
should be interpreted as descriptive statistics of the 754 annotated outputs per model in the full
Politics validation set. The human evaluation aims to find factual errors and the patterns that recur
across models, and does not aim to identify which model is better than the others.
     These error patterns are not captured by the automatic metrics in Section 4.3 (Tables 4.1
and 4.2), which score all four models within a narrow range and cannot reliably identify the
underlying problems in the generated text. The human error-annotation protocol gives a more
detailed assessment of factual accuracy, as it identifies factual errors in 13% to 18% of the outputs,
assigns each error to a category, and shows exactly where the neural models struggle.
     The qualitative analysis provides further insight into how these errors occur. Several WORD
errors require the model to infer relations that the highlighted input does not state explicitly, such
as determining whether a candidate won or lost from the vote counts. NUMBER errors also
involve numerical reasoning, including distinguishing votes from seats, comparing percentages,
and generating unsupported margins. Some examples contain multiple values within a single
field, while others omit neighbouring cells that could provide additional context for interpreting
the highlighted cell values. CONTEXT errors further show that the models can combine correct
entities, roles, or dates in an incorrect factual relation. The inter-annotator discussion (Section 4.5)
also showed that the CONTEXT definition might overlap with other categories, which made the
category boundaries less clear in some cases.
     Some recurring error patterns suggest possible relationships between input quality and the
factual errors observed in the generated outputs, but this chapter does not examine these relationships
in sufficient detail to determine whether the input characteristics directly cause the errors. Chapter 5
examines the input-quality problems in more detail and evaluates whether transforming the input
reduces factual errors. It also extends the analysis to additional models to examine whether the
identified issues generalise.

Chapter 5


Addressing Input Problems in the ToTTo Dataset

Chapter 4 showed that automatic evaluation metrics rank outputs by a single score and do not capture
the individual errors that manual error analysis reveals. The analysis identified recurring cases
where specific inputs led to factual errors in the generated output; for example, some highlighted
cells contain non-atomic values and some inputs omit the neighbouring cells that the model needs as
context to generate faithful output. These cases suggest that factual errors may arise from problems
in the input data.
      Dušek et al. (2019) corrected input-reference misalignment (slot-value pairs) in the E2E
training data (see Figure 2.7 in Chapter 2) and showed that models trained on the cleaned data
produced more faithful output. The E2E slots are consistent across the dataset, with eight slot
types in total, such as name, food type, price range, and others, so the automated correction is
straightforward. For the ToTTo Politics dataset studied in Chapter 4, the 754 validation set inputs
contain 892 distinct column headers, which reflect the heterogeneous structure of Wikipedia tables,
so analysing the column headers in the training set (approximately 4,800 to 5,000 Politics inputs)
is difficult. For this reason, this chapter leaves the training set unchanged and instead manually
transforms1 the validation-set inputs before generation.
      This chapter addresses RQ2: to what extent input-quality interventions that convert a non-
standard input into a standard tabular form reduce factual errors. This study breaks it down into
three sub-questions:

  RQ2.1 Which characteristics of the input account for the factual errors in the ToTTo Politics
            outputs?

  RQ2.2 To what extent does transforming the input reduce factual errors in the fine-tuned T5
            models?

  RQ2.3 Does the effect of input transformation generalise to other models such as L LAMA 2, and
            how does it vary with model type and size?

      Section 5.1 presents the pilot study, which annotates the errors from two fine-tuned T5 models
and examines the input characteristics behind each error. Section 5.2 groups these inputs into
different types of input problems. Section 5.3 details the manual transformation procedure for
each type. Section 5.4 reports the factual errors before and after transformation, first on the two
    1 The published version of this study (Sundararajan et al., 2024) describes these changes as corrections. This thesis

calls them transformations instead, because the original inputs are not wrong but are in a non-standard format.

5.1. P ILOT S TUDY                                                                                       83

fine-tuned T5 models and then on the two prompted L LAMA 2 models; it also summarises results
for each input problem and reports the inter-annotator agreement. Section 5.5 discusses the error
reductions across all models, and Section 5.6 concludes the chapter. This work was conducted in
2023 and published at the NAACL 2024 main conference (Sundararajan et al., 2024).

5.1     Pilot Study
This pilot study examines the two models’ outputs in more detail and develops a hypothesis based
on recurring input problems. Table 5.1 summarises how this pilot study relates to the error analysis
in Chapter 4, showing what is the same and what differs.

 Criterion             Chapter 4 (Error Analysis)                 This chapter (Pilot Study)

 Similarities

 Dataset               ToTTo Politics validation set (754 sam-    ToTTo Politics validation set (754 sam-
                       ples)                                      ples)

 Evaluation            Manual annotation by the author (fol-      Manual annotation by the author (follow-
                       lowing Chapter 3)                          ing Chapter 3)

 Differences

 Fine-tuned models     M1 (T5-base) and three GEM outputs         T5-base and T5-large
                       (GM2–GM4)

 Checkpoints           M1 (T5-base) is fine-tuned, so its         Both T5-base and T5-large are fine-
                       checkpoint is available; the three GEM     tuned by the author, so their checkpoints
                       outputs are released without check-        are available
                       points and cannot be rerun

 Training input        Includes the section text as part of the   Excludes the section text from the input
                       input

 META-DATA             Initial classification set aside 46 sam-   No separate META-DATA issues cate-
                       ples as META-DATA issues, where the        gory; these samples are examined as part
                       highlighted cells did not match the ref-   of input problems (Section 5.2)
                       erence

 Added content         Classified as NOT-CHECKABLE                Replaced with ADDITION, for unsup-
                       when it cannot be verified                 ported content the input does not provide

 CONTEXT error         Broader definition; annotation guide- Narrower; marked only when no NAME,
                       lines unclear for this category       WORD, or NUMBER error applies

 Purpose               Compare error profiles across models       Identify recurring input problems

      Table 5.1: Comparison between the error analysis in Chapter 4 and the pilot study
      in this chapter. The table lists what the two analyses share (dataset and evaluation) and
      how they differ (models, training input, category definitions, and purpose).


5.1.1      Models
Chapter 4 analyses M1, an independently fine-tuned T5-base model, along with three released
GEM benchmark outputs (GM2, GM3, and GM4). Although Chapter 4 uses the GEM outputs to

5.1. P ILOT S TUDY                                                                                               84

compare error profiles across models, the released outputs do not include their respective model
checkpoints2 , so this chapter cannot rerun those models for further analysis. The M1 checkpoint
from Chapter 4 is available, but this pilot study fine-tunes a new T5-base model to apply minor
changes to the training configuration; it also fine-tunes T5-large. Both models use the ToTTo
training data, with standard cross-entropy loss, following the baseline approach of Kale and Rastogi
(2020). Each model receives the linearised representation of the highlighted table cells as input, as
described in Figure 4.1.
     The experiment trains T5-base on all 120,761 samples on the University of Aberdeen HPC
cluster, Maxwell3 , with a GeForce RTX 2080 GPU. It trains T5-large on a subset of 50,000 samples
on a cloud A100 instance4 to keep the compute costs within budget. This study uses a constant
learning rate of 0.0001, with the encoder length set to 512 tokens and the decoder length set to 128
tokens. Table 5.2 lists the fine-tuning configuration for both models.

                               Configuration            T5-base        T5-large
                               Training samples         120,761         50,000
                               Batch size                  2               4
                               Beam size                  10               5
                               Training steps           180,000         9,000
                               GPU                     RTX 2080          A100
                               Training time            ∼7 days        <48 hours

     Table 5.2: Fine-tuning configuration for T5-base (220 million parameters) and T5-large (770
     million parameters) (Raffel et al., 2020) on the ToTTo dataset.


5.1.2    Error Annotation
The pilot study evaluates both models on the 754 Politics samples in the ToTTo validation set.
The author manually annotates all 1,508 outputs, following the protocol defined in Chapter 3.
The annotation classifies each output as having no error, omissions, or one or more errors (see
Table 5.3a).
     Omissions occur when the output leaves out one or more input details without introducing
false content, that is, it contains no errors. Omissions fall outside this thesis’s focus on factual
accuracy, and this study reports them only to show the models’ overall behaviour. For an output
with errors, the author marks each error span, whether individual or grouped tokens as defined in
Section 3.3.2, and assigns it to a category (see Table 5.3b). An output may contain more than one
error, so the per-category counts record more errors than the number of outputs classified as having
errors. An output that both omits some input information and states something false counts as an
error, not an omission.
     Chapter 4 grouped 46 of the 754 samples as META-DATA issues (see Table 4.3a), where the
highlighted cells did not match the reference or when the input included irrelevant cells, and set
these aside from its error counts. This chapter examines these samples as part of input problems
and does not use a separate META-DATA category (Table 5.3a).
   2A checkpoint is a saved version of a model’s learned weights. A model needs the weights fine-tuned for the ToTTo

task to generate output on new input, and loads them from the checkpoint saved during training.
   3 https://www.abdn.ac.uk/research/digital/platforms/high-performance-computing-hpc/

hpc-research/
   4 https://console.runpod.io/

5.1. P ILOT S TUDY                                                                                                   85

      This pilot study makes two changes to the taxonomy applied in Chapter 4. First, it uses
ADDITION in place of NOT-CHECKABLE. NOT-CHECKABLE is more relevant for the NBA
game summaries in Chapter 6, where outputs make season-level claims beyond the input (game-
level data); ADDITION is more appropriate for ToTTo Politics, where outputs add plausible but
unsupported content that the input does not provide. Second, it applies a narrower CONTEXT rule
and marks a span as CONTEXT only when the error combines correct entities into an incorrect
relation and no other category describes it.
5.1.3     Results
Table 5.3a reports the sample-level count from the manual error annotation. T5-base produces
error-free output on 47% of the samples and T5-large on 60%. T5-base omits input details in 36%
of samples, and T5-large in 29%.


                                                        T5-base (T5-b)        T5-large (T5-l)
                       Category
                                                        Count         %       Count        %
                       No Error                           358         47       450         60
                       Omissions                          272         36       218         29
                       Errors                             124         17        86         11

                       Total Samples                            754                  754

(a) Sample-level counts. Outputs are classified as having no error, an omission, or at least one factual error. Samples
classified as omissions are excluded from the individual error annotation.



                       Category                          T5-base (T5-b)       T5-large (T5-l)
                       WORD                                     62                    31
                       NAME                                     13                    12
                       DATE-DIMENSION                            7                    6
                       NUMBER                                   12                    5
                       OTHER                                     5                    2
                       CONTEXT                                  13                    16
                       ADDITION                                  2                    2
                       NON-ENGLISH                              20                    21

                       TOTAL ERRORS                             134                   95

(b) Individual error counts by category, from the Errors row of Table 5.3a. A single sample can contain more than one
error, so the total number of individual errors exceeds the number of samples containing errors in Table 5.3a.


      Table 5.3: Manual error analysis of the T5-base and T5-large outputs on the Politics domain
      of ToTTo (754 samples each). The analysis first classifies outputs at the sample level and then
      annotates individual errors in outputs containing factual errors.

      T5-base produces errors for 124 of the 754 inputs (17%), and T5-large produces errors for 86
inputs (11%). Both models are evaluated on the same 754 inputs, and 41 of these inputs produce
errors in both models. In total, 169 distinct inputs (124 + 86 − 41) produce an error in at least

5.2. I NPUT P ROBLEMS                                                                                             86

one model. The pilot study examines these error outputs with their corresponding input tables to
identify recurring input problems.
      Table 5.3b reports the individual error counts by category. WORD is the most frequent category
in both models. NON-ENGLISH is the next most frequent, with 20 errors in T5-base and 21 in
T5-large. NON-ENGLISH is not a factual error but an encoding failure, where Unicode characters
in non-English names are dropped5 . Section 5.2 explains each error category with examples and
traces it to the underlying input.
      The input tables behind the error outputs share a common characteristic that departs from a
standard tabular form. This observation motivates the chapter’s hypothesis.
Hypothesis. Based on the insights from this analysis, this chapter hypothesises that a table-to-
text model produces factual errors when the tabular input is not in a standard form. The main
study tests this hypothesis by transforming the input into a standard form and re-annotating the
outputs generated from the transformed input with the same protocol, to measure whether this
transformation reduces the factual errors.

5.2      Input Problems
The error annotation in the pilot study examined the corresponding input table behind each error.
These inputs share a set of recurring problems, which this chapter categorises into two types:
generic problems that can occur across tabular datasets, and problems specific to the ToTTo Politics
data. Figure 5.1 shows the two types and the problems within each type.
      From the pilot analysis of the two T5 models, non-atomic cells are the most common input
problem (27%), followed by insufficient input (25%), longer inputs and nested headers (18%),
politics-specific symbols and uninformative cell values (17%), list and ordering of leader names
(16%), and complex tables (4%). An input can exhibit more than one problem, so these percentages
do not sum to 100%.
5.2.1     Generic Input Problems
Non-atomic cells. A table cell combines several values, such as a leader’s name, party, and vote
share, instead of one atomic value per cell. Figure 5.3 shows an example: the original input holds
several candidates in one Candidates cell, and the transformed input separates them into individual
rows and columns.
Insufficient input. In some cases, the necessary cells are not highlighted in the tabular input, which
leads to incorrect output. This is the most straightforward problem to correct, as the missing values
are already present in the table.
Complex table. Some table cells contain sentence-form descriptions, such as ‘Incumbent lost
renomination. New senator elected. Democratic gain.’, rather than discrete values. This text has no
clean tabular form, and the model produces errors when it treats the description as a data value.
   5While exploring the source of these errors, this study also fine-tuned BART and a T5-base model with LATTICE

(Wang et al., 2022) on the ToTTo dataset. LATTICE is an architectural change to the attention mechanism, proposed for
the table-to-text task (see Section A.1). The manual error annotation showed that BART did not produce NON-ENGLISH
errors, whereas the T5 models did, which suggests that this error is specific to the T5 models, likely from how they
tokenise non-English characters, rather than an input problem. Because this study focuses on addressing input problems
instead of comparing multiple models, BART and the T5-base with LATTICE are not included in the pilot study results
or the main study. The main study reports T5-base and T5-large from the pilot and the L LAMA 2 models, consistent with
this work published in Sundararajan et al. (2024).

5.3. M AIN S TUDY                                                                                                      87

                                                                             E.g. one cell holds multiple values
                                                     Non-atomic cells
                                                                             (candidate name, party, and votes)



                                                                          E.g. two candidates are in the input, but
                                                    Insufficient input
                                                                           one candidate's vote share is missing
                                   Generic

                                                                             E.g. sentence-form text instead of
                                                      Complex table
                                                                                      discrete values



                                                  Long input and nested      E.g. 435 rows, with group headings
              Input Problems
                                                         headers                  nested between the rows




                                                       Symbols and        E.g. '±' header instead of 'change in vote
                                                   uninformative values       share from the previous election'

                               Dataset specific

                                                   List and ordering of   E.g. the candidate named first is reported
                                                      leader names              as the winner, even if they lost




      Figure 5.1: Input problems in the ToTTo Politics data, grouped into generic and dataset-specific
      problems. The dashed boxes give a brief example of each input problem.


Such tables often combine this problem with others, such as non-atomic cells, insufficient input,
and others.
Long input. Long tables have many rows that produce a very long linearised input, and their nested
headers do not show which header applies to the highlighted cell value. Models produce more
errors on these inputs.

5.2.2    Politics Domain-Specific Input Problems
Symbols and uninformative values. Some column headers use the symbol ± in place of a clear
label such as swing percentage or change in seats compared to the previous election. Uninformative
details such as abbreviations may also appear in cell values without a clear meaning. In both cases,
these do not provide any guidance to the model for generating the correct output.
List and ordering of leader names. When the input contains a list of several leader names, the
model favours the leader whose name appears first, whether in the page title (ToTTo’s metadata)
or the first highlighted cell, even when that leader lost the election. This problem is compounded
when a leader’s row has missing values, such as an opponent’s name or vote count, or when the cell
values are non-atomic.
      The main study applies transformations (see Section 5.3.2) to each input problem identified in
the pilot study. Before describing these transformations, the next section outlines the transition in
neural table-to-text models that motivates the choice of models for the main study.

5.3     Main Study
5.3.1    Models
From Fine-tuning to Prompting
The pilot study used fine-tuned T5 models in late 2022, before neural text generation shifted towards
much larger pretrained language models, such as BLOOM (Workshop, 2024) and L LAMA (Touvron
et al., 2023), which perform new tasks through natural-language prompting and support longer

5.3. M AIN S TUDY                                                                                            88

context lengths6 . The model weights of large language models (LLMs) such as L LAMA were
openly released at the time of the main study, which extends the analysis to prompted LLMs to
examine whether the identified input problems also affect these new models.
Model Inclusion Criteria
The main study retains the two fine-tuned T5 models from the pilot study and evaluates their output
on the transformed input, using the same manual error-annotation protocol. Both models were
fine-tuned by updating all model layers, a standard way to adapt a model to a downstream task. The
study also evaluates L LAMA 2-7B and L LAMA 2-13B with zero-shot prompting7 . L LAMA 2 was
selected as a state-of-the-art LLM with openly released model weights at the time of this study,
and its context length of 4,096 tokens is sufficient for the ToTTo inputs. The 7B and 13B sizes fit
the available compute (see the L LAMA 2 setup below). Prompting remains the dominant way to
use large language models in 2026. It applies even to the more complex data-to-text tasks now
supported by larger context windows, such as the play-by-play summaries examined in Chapter 6.
L LAMA 2 setup
The L LAMA 2 models use the official weights released by Meta and are quantised to 4-bit integers8 .
A preliminary comparison of the full-precision weights on a GPU and the 4-bit quantised models on
a CPU found no difference in the annotated errors on the ToTTo Politics data. This study therefore
uses the 4-bit quantised models, which reduce computational cost and run inference locally on a
macOS CPU. The temperature is set to 0.0, which produced fewer errors.
Prompts
The study uses two zero-shot prompts for the L LAMA 2 models (Figure 5.2). The generic prompt is
applied to the original inputs and to transformed inputs without party, candidate, and vote fields, and
asks the model to summarise the input in a single sentence using only the given information. The
field-guided prompt is applied to the transformed inputs that contain these fields, and asks the model
to identify the party, candidate, and votes for each candidate, determine the winner, and combine
this information into a single sentence. Both prompts include the page title and section title from
the ToTTo metadata. Chain-of-thought prompting (Kojima et al., 2022) was also explored, but it
produced unfaithful output, especially for the original non-standard inputs, as the model drew on its
parametric knowledge instead of grounding its output in the input, and repeated statements without
forming a coherent summary. Simple prompts that restrict the model to the given information were
better suited to this study’s focus on faithfulness.
5.3.2    Input Transformation
The main study applies the transformations for the identified input problems manually. As discussed
at the start of this chapter, the 754 ToTTo Politics validation inputs contain 892 distinct column
headers, which makes a single automated transformation script impractical. This study follows a
   6 Context length is the maximum number of tokens a model can process at once to generate text. The T5 encoder

used 512 tokens, and the 2022–2023 models such as BLOOM and L LAMA around 2,048 tokens, which L LAMA 2 later
doubled to 4,096.
   7 A preliminary experiment fine-tuned a 7B L LAMA model on ToTTo with Low-Rank Adaptation (LoRA) (Hu et al.,

2021), a parameter-efficient fine-tuning method, but it did not show a clear improvement over prompting.
   8 The official weights are available at https://ai.meta.com/resources/models-and-libraries/

llama-downloads/, and the models are quantised following the instructions at https://github.com/ggerganov/
llama.cpp.

5.3. M AIN S TUDY                                                                                      89

  Generic prompt (original inputs, and transformed inputs without election fields)

  The task is to summarise the information from the given input table data into a single coherent
  sentence. Use only the information mentioned in the input table data.
  Input table data:
  Page title: List of Japanese prime ministers by longevity
  Section title: Longevity of Japanese prime ministers
  Prime Minister: Sanetomi Sanjō; Date of death: 28 Feb 1891; Lifespan: 53 years, 352 days


  Field-guided prompt (transformed inputs with candidate, party and vote share fields)

  Given the input table data, the task is to: (i) identify the party name, candidate name, and the
  number of votes received by each candidate; (ii) determine the winner based on the highest
  number of votes, then combine the information from (i) and (ii) into a single coherent sentence.
  Use only the information mentioned in the input table data.
  Input table data:
  Page title: 2014 United States Senate elections
  Section title: Elections leading to the next Congress
  State: Alaska; Candidate: Dan Sullivan; Party: Republican; % Votes: 48.0
  State: Alaska; Candidate: Mark Begich; Party: Democratic; % Votes: 45.8
  ...
  State: Virginia; Candidate: Mark Warner; Party: Democratic; % Votes: 49.1
  State: Virginia; Candidate: Ed Gillespie; Party: Republican; % Votes: 48.3
  ...

     Figure 5.2: Two zero-shot prompts used for the L LAMA 2 models. The input appears in a
     simplified field-value form for readability. The model receives it in the ToTTo linearised text
     format of Parikh et al. (2020) (Figure 4.1), the same format the fine-tuned T5 models receive.



systematic procedure to apply manual fixes to the input problems, and formalises the procedure as
pseudocode in Algorithm 1.
     The procedure has six main steps. It first checks whether the table exceeds the row or column
limits (Algorithm 2). If the table is too large, the procedure returns a request to simplify it, and
the author reduces the table before running the procedure again on the smaller table. If the table
is within the limits, the procedure records the order of leader names (Algorithm 3), and applies
the four transformations detailed in Section A.2: Algorithm 4 splits non-atomic cells, Algorithm 5
fixes nested and misaligned headers, Algorithm 6 adds missing cells or headers from the source
table, and Algorithm 7 replaces symbols and uninformative cell values with explicit semantic
labels and expands party abbreviations. This study addresses the complex table problem through
these transformation operations where applicable; however, some complex tables cannot be fully
resolved through input transformation. The following subsections describe each transformation
with examples.
Non-atomic cells
Figure 5.3 shows the transformation for a non-atomic Candidates cell. On the original input, the
models produce factual errors: the T5-base output misattributes vote shares, and the L LAMA 2-7B
output adds unsupported content drawn from its parametric knowledge. On the transformed input,

5.3. M AIN S TUDY                                                                                 90

Algorithm 1 Manual procedure for transforming the ToTTo input into a standard tabular form
Input: Tabular data T and title metadata from ToTTo
Output: Transformed or original tabular data with recorded leader order, or a request to simplify
   the table

 1: if T exceeds the row or column limits (Algorithm 2) then
 2:      return a request to manually simplify T                  ▷ manually simplify and re-run
 3: end if
 4: Record leader order: Record the sequence of leader names in the title and rows (Algorithm 3).
 5: Initialise: Set transformedInput to false.
 6: Non-atomic cells: Separate non-atomic cell values into individual columns; set transformedIn-
    put to true if T is transformed (Algorithm 4).
 7: Headers: Flatten nested headers and realign misaligned headers; set transformedInput to true
    if T is transformed (Algorithm 5).
 8: Missing values: Include missing cells or headers from the source table; set transformedInput
    to true if T is transformed (Algorithm 6).
 9: Symbols and headers: Replace domain-specific symbols and uninformative headers with
    explicit semantic labels, and expand party abbreviations where required; set transformedInput
    to true if T is transformed (Algorithm 7).
10: if transformedInput then
11:      return transformed T with the recorded leader order
12: else
13:      return original T with the recorded leader order
14: end if



where each candidate occupies its own row and each value its own cell (atomic values), the T5-base
and L LAMA 2-7B outputs are error-free. Some models omit other candidates’ details, but all
models avoid these factual errors once the input is atomic.

Insufficient input
Insufficient input is a data annotation problem that arises from how ToTTo was created: each
example pairs a reference sentence with only a subset of the Wikipedia table cells as input. This
subset sometimes omits cells the reference sentence relies on, so the highlighted input is incomplete
and the model cannot produce a correct output. The transformation includes the missing values
from the neighbouring cells in the source table (Algorithm 6).
      Figure 5.4 shows an example where the party and vote share of one candidate are not high-
lighted. L LAMA 2-13B then misattributes the vote shares, reporting Norton’s result as 7.54%
(Simonds’ value) and giving Simonds an unsupported vote share. Once the missing cells are
included, all models produce correct output.

Complex table
Complex tables present the election result in sentence form rather than as discrete cells, so this
input cannot be fully transformed. The transformation only separates the non-atomic values in the
Candidate column; the sentence-form details in the Results column remain. Before transformation,
L LAMA 2-7B produced additional errors, including content not present in the input, alongside the
CONTEXT error. After transformation, T5-base, T5-large, and L LAMA 2-7B still produce the
CONTEXT error “the incumbent senator Coe I. Crawford lost renomination to Edwin S. Johnson,

5.3. M AIN S TUDY                                                                                         91


(a) Original input with highlighted cells            (b) Transformed input with highlighted cells
 State      Candidates                              State      Candidate          Party           % Votes
 Alaska     Dan Sullivan (Republican) 48.0%         Alaska     Dan Sullivan       Republican      48.0%
            Mark Begich (Democratic) 45.8%          Alaska     Mark Begich        Democratic      45.8%
            Mark Fish (Libertarian) 3.7% Ted        Alaska     Mark Fish          Libertarian      3.7%
            Gianoutsos (Independent) 2.0%           Alaska     Ted Gianoutsos     Independent      2.0%
 Virginia   Mark Warner (Democratic) 49.1%          Virginia   Mark Warner        Democratic      49.1%
            Ed Gillespie (Republican) 48.3%
                                                    Virginia   Ed Gillespie       Republican      48.3%
            Robert Sarvis (Libertarian) 2.4%
                                                    Virginia   Robert Sarvis      Libertarian      2.4%
 T5-base before: Alaska: Dan Sullivan (R) defeated Mark Begich (D) 45.8% toW 3.7%U and Ted
 Gianoutsos (Independent) 2.0%, and Virginia: Mark Warner won 49.1% toW 2.4%U .
 T5-base after: Alaska was won by Dan Sullivan (R) with 48.0% of the vote, and Virginia was won by
 Mark Warner (D) with 49.1% of the vote.
 L LAMA 2-7B before: 2014 United States Senate elections were held on November 4A , 2014. The
 Republican Party gained control of the Senate for the first time since 2006. The Democrats lost
 their majority in the Senate and Republicans won a net gain of eight seats to take control of the
 chamber with a 54-46 majority[....]A
 L LAMA 2-7B after: In the United States Senate elections of 2014, Dan Sullivan (Republican) won in
 Alaska with 48.0% of votes against Mark Begich (Democratic) who got 45.8%. In Virginia, Mark Warner
 (Democratic) won with 49.1% of votes against Ed Gillespie (Republican) who got 48.3%.


     Figure 5.3: Example of non-atomic cells in the input. In the original input, each Candidates
     cell contains multiple candidate names, parties, and vote percentages. In the transformed input,
     these values are separated into individual rows and columns.




(a) Original input with highlighted cells             (b) Transformed input with highlighted cells
 1996 United States House of Representatives            1996 United States House of Representatives
 election                                               election
 Party      Candidate         Votes    %                Party      Candidate         Votes    %
 Democratic Eleanor Holmes 134,996 90.00                Democratic Eleanor Holmes 134,996 90.00
            Norton (inc.)                                          Norton (inc.)
 Republican Sprague Simonds 11,306 7.54                 Republican Sprague Simonds 11,306 7.54

 L LAMA 2-13B before:                                   L LAMA 2-13B after:
 Eleanor Holmes Norton (inc.) won with 7.54%U           Democratic Party candidate Eleanor Holmes Nor-
 of the vote. Sprague Simonds was the Republican        ton won with 90% of the vote. Republican Party
 candidate and received 22.38%U of the vote.            candidate Sprague Simonds received 7.54%.
     Figure 5.4: Insufficient input. The original input did not include the party and vote share of the
     first candidate. With both cells included, the L LAMA 2-13B output has no NUMBER errors.




a Democrat candidateC ”. Losing renomination means the senator failed to be nominated in the
primary, not that he lost the seat to an opponent, so the model makes an unsupported assumption
about the input. L LAMA 2-13B made no factual errors before transformation but produced a
generic summary that did not name the leaders. After transformation, it names Crawford and
Johnson and states the renomination correctly, with only an added date as an ADDITION error
(Figure 5.5).

5.3. M AIN S TUDY                                                                                     92


(a) Original input with highlighted cells
  Page Title: 1914 United States Senate elections
                 Incumbent
   State                                        Results                          Candidates
            Senator       Party
  South       Coe I.    Republican          Incumbent lost            Edwin S. Johnson (Democratic)
  Dakota Crawford                    renomination. New senator          48.32% Charles H. Burke
                                      elected. Democratic gain.           (Republican) 44.47%

(b) Transformed input with highlighted cells
 Page Title: 1914 United States Senate elections
  State    Incumbent Incumbent                 Results              Candidate     Candidate Candidate
            Senator       Party                                      Senator        Party    votes %
 South       Coe I.    Republican           Incumbent lost           Edwin S.     Democratic 48.32%
 Dakota Crawford                     renomination. New senator       Johnson
                                      elected. Democratic gain.
 South       Coe I.    Republican           Incumbent lost          Charles H.    Republican    44.47%
 Dakota Crawford                     renomination. New senator       Burke
                                      elected. Democratic gain.
 T5-base after: In South Dakota, Republican Coe I. Crawford lost renomination to Democrat Edwin S.
 JohnsonC .
 L LAMA 2-7B after: 1914 United States Senate elections were held on November 3,A 1914. In South
 Dakota, Coe I. Crawford, the Republican incumbent Senator lost renomination to Edwin S. JohnsonC , a
 Democratic candidate. Charles H., the Republican candidate also ran for the seat but he was defeated by
 Johnson. Therefore, it is a Democratic gain in this election.
 L LAMA 2-13B after: 1914 United States Senate elections were held on November 3A , 1914 to elect
 members of the United States Senate in various states. Races leading to the 64th Congress included
 South Dakota where Coe I. Crawford (Republican) lost renomination and Edwin S. Johnson
 (Democratic) was elected.

     Figure 5.5: Complex table input problem. The sentence-form Results cell cannot be trans-
     formed, so the transformation only splits the Candidates column. Outputs before transformation
     are not shown for readability. After transformation, T5-base and L LAMA 2-7B still produce
     CONTEXT errors, and both L LAMA 2 models add an unsupported date.


Long input
Long tables with nested headers produce a long and irregular linearised input. Figure 5.6 shows a
435-row example in which term-group headings are embedded as rows. Such nested headers are
common in Wikipedia tables. ToTTo preprocessing attaches a highlighted cell’s row and column
headers to that cell, so a nested structure attaches many irrelevant values as headers to a single
cell, and the model cannot identify which header applies to generate a meaningful description.
These spurious headers vary with each table’s structure and have no simple automated fix, so the
transformation is applied manually. Following Algorithm 1, the table is reduced to 20 rows, and the
nested headers are flattened into a single column (Algorithm 5). On the original input, T5-large
produces content drawn from the irrelevant term headers, and L LAMA 2-13B generates incomplete
output. After transformation, both models produce the correct output.
Symbols and uninformative values
Some column headers contain only a symbol, such as ±, which does not explicitly state what the
value means. Election tables often have two percentage columns, the vote share in this election
(%) and swing percentage, i.e., the change in vote share from the previous election (±). The

5.3. M AIN S TUDY                                                                                   93


(a) Original input with highlighted cells
 Page Title: List of members of the United States House of Rep-
 resentatives in the 67th Congress by seniority
 Section Title: List of Representatives by seniority
 Rank Representative             Party District Seniority date
 Twenty-three non-consecutive terms
 1        Joseph G. Cannon       R        IL-18      March 4, 1915
 Fifteen consecutive terms
 2        Frederick H. Gillett R          MA-2       March 4, 1893
 Fourteen non-consecutive terms
 3        Henry A. Cooper        R        WI-1       March 4, 1921
 One term
 4        ...                    ...      ...        ...
 435      Adam M. Wyant          R        PA-22      March 4, 1921
 Members joining the House, after the start of the Congress

 T5-large before: The 435th member of the United States House of Representatives in the 67th Congress
 was a member who joined the House after the start of CongressC .
 L LAMA 2-13B before: List of Representatives by seniority The table below lists the 100.O

(b) Transformed input with highlighted cells
 Page Title: List of members of the United States House of Representatives in the
 67th Congress by seniority
 Section Title: List of Representatives by seniority
 Rank Representative            Party     District Seniority         Term details
                                                     date
 1      Joseph G. Cannon        R         IL-18      March 4, 1915 Twenty-three non-consecutive
                                                                     terms
 2      Frederick H. Gillett R            MA-2       March 4, 1893 Fifteen consecutive terms
 3      Henry A. Cooper         R         WI-1       March 4, 1921 Fourteen non-consecutive terms
 4      ...                     ...       ...        ...             One term
 435    Adam M. Wyant           R         PA-22      March 4, 1921 One term

 T5-large after: There are 435 members of the United States House of Representatives in the 67th
 Congress.
 L LAMA 2-13B after: The table shows that there are 435 representatives in the 67th Congress, and they
 are ranked according to their seniority.

     Figure 5.6: Long input and nested headers. The original 435-row input has nested
     term headers (a), and T5-large produces content from the irrelevant headers while
     L LAMA 2-13B generates incomplete output. The transformation flattens the nested
     headers into a Term details column and keeps only the first and last ten ranks (b), which
     removes the errors in both models.


transformation replaces the ± header with a description of this change, which distinguishes it from
the vote share column. In other samples, it also expands abbreviated coalition party names. In the
example in Figure 5.7, all models produce errors on the original input. After the header is changed
to ‘±% difference compared with the previous election’, both L LAMA 2 models produce correct
output, whereas both fine-tuned T5 models still produce errors. For readability, Figure 5.7 shows

5.3. M AIN S TUDY                                                                                      94


(a) Original input with highlighted cells (b) Transformed input with expanded header
     Page Title: 2012 Cardiff South and        Page Title: 2012 Cardiff South and Penarth by-
     Penarth by-election                       election
     Party                %      ±             Party                %      ± % difference with
                                                                           previous election
     Conservative         19.9 8.4
                                               Conservative         19.9 8.4
     Liberal Democrat     10.8 -11.5
                                               Liberal Democrat     10.8 -11.5

T5-large before: In the 2012 Cardiff South and Penarth by-election, the Liberal Democrats wonW 11.5%
of the vote.
T5-large after: In the 2012 Cardiff South and Penarth by-election, the Liberal Democrats lost byW
11.5%.
L LAMA 2-13B before: 2012 Cardiff South and Penarth by-election was wonW by the Liberal
Democrats with a marginW of -11.5%.
L LAMA 2-13B after: 2012 Cardiff South and Penarth by-election saw Liberal Democrat candidate lose
by 11.5% of the vote compared to the previous election.

     Figure 5.7: Uninformative header. The original header contains only ± (Figure 5.7a). After
     the explicit semantic header is included (Figure 5.7b), L LAMA 2-13B no longer produces the
     WORD errors, whereas T5-large still does.


only the T5-large and L LAMA 2-13B outputs.
List and ordering of leader names
The transformation does not change the order of leader names in the title. Instead, it records the
leader-name order (Algorithm 3) to examine whether this ordering contributes to the errors, and
whether the transformations described earlier resolved them.
     In Figure 5.8, the title leader ‘Chuck DeVore’ lost the Republican nomination among four
other candidates. On the original input, T5-large reports incorrect vote shares and wrongly states
that DeVore was defeated by candidates who received fewer votes, producing NUMBER and
CONTEXT errors from the missing data. After the transformation includes the votes and party
details for all candidates, both L LAMA 2 models produce the correct output (only two model
outputs are presented in Figure 5.8 for readability). However, T5-large still states that DeVore was
defeated by candidates who received fewer votes. This error cannot be classified as a NUMBER
or WORD error: the vote shares are now correct, but the model draws the wrong conclusion from
them, treating lower-polling candidates as having defeated DeVore. While the author captures this
reasoning error as a CONTEXT error, the inter-annotator agreement reveals it to be a boundary
case between CONTEXT and the other categories, as discussed further in Section 5.5. Both T5
models retain these errors, likely from patterns learned during fine-tuning on ToTTo.
     Figure 5.9 shows an example where input transformation does not fully resolve the errors.
Joseph Haslet ran for Governor in 1804 and 1807 and lost both elections, yet the models favour him
as the winner. The transformation is limited to including the party name and changing the header
from Subject to Candidate, a minimal change made to test whether the header semantics affect
the output. Despite this, T5-large still reports Haslet as defeating both opponents, and L LAMA
2-13B reports only the 1807 result correctly, while still reporting Haslet as the winner in 1804.
This limitation, where the model favours a leader named in the page title, is discussed further in
Section 5.5.

5.3. M AIN S TUDY                                                                                                 95


(a) Original input with highlighted cells                (b) Transformed input with highlighted cells
 Page Title: Chuck DeVore                                   Page Title: Chuck DeVore
 Section Title: As U.S. Senate Candidate                    Section Title: As U.S. Senate Candidate
 Party        Candidate         Votes            %          Party        Candidate         Votes               %
 Republican Carly Fiorina       1,315,429        56.4       Republican Carly Fiorina       1,315,429           56.4
 Republican Tom Campbell 504,289                 21.7       Republican Tom Campbell 504,289                    21.7
 Republican Chuck DeVore 452,577                 19.3       Republican Chuck DeVore 452,577                    19.3
 Republican Al Ramirez          42,149           1.8        Republican Al Ramirez          42,149              1.8
 Republican Tim Kalemkar- 19,598                 0.8        Republican Tim Kalemkar- 19,598                    0.8
              ian                                                        ian

(c) Outputs before and after transforming the input
 T5-large before: DeVore was defeated by Republican Tom Campbell (56.4%)U , Al Ramirez (19.3%),
 and Tim Kalemkarian (21.7%)C .
 T5-large after: DeVore was defeated in the U.S. Senate race by Republican nominees Carly Fiorina
 (56.4%), Tom Campbell (21.7%), Al Ramirez (1.8%) and Tim Kalemkarian (0.8%).C

 L LAMA 2-13B before: Carly Fiorina is the leading candidate for U.S. Senate with 56.4% of the vote,
 followed by Tom Campbell with 20.3%U , Chuck DeVore with 19.3%, and Al Ramirez with 4.0%U .
 L LAMA 2-13B after: The Republican Party candidate who won the most votes in the U.S. Senate election
 was Carly Fiorina with 56.4% of the total votes.

     Figure 5.8: List and ordering of leader names. Original and transformed input with model
     outputs before and after transformation. After transformation, T5-large still states that DeVore
     was defeated by candidates who received fewer votes, a CONTEXT error, whereas L LAMA
     2-13B no longer produces the NUMBER errors. Only T5-large and L LAMA 2-13B are shown
     for readability.


(a) Original input with highlighted cells
  Page Title: Joseph Haslet
  Section Title: Almanac
  Year Office          Subject         Party            % Votes          Opponent             Party        %
                                                                                                          Votes
 1804 Governor        Joseph Haslet      Republican       48%        Nathaniel Mitchell     Federalist    52%
 1807 Governor        Joseph Haslet      Republican       48%          George Truitt        Federalist    52%
 T5-large before: Joseph Haslet was electedW Governor in 1804, defeatingW Federalist Party candidate Nathaniel
 Mitchell in the election of 1807.
 L LAMA 2-13B before: 1804, Joseph Haslet was electedW governor with 48% of the vote. In 1807, he was
 re-electedW with 48% of the vote.

(b) Brief summary of the transformed input and model outputs
 Transformed input: the Subject header is renamed Candidate, and the Party cells for Haslet are added to the
 highlighted input; all other cells are unchanged.
 T5-large after: In 1804 and 1807, Republican Joseph Haslet defeatedW Federalist Nathaniel Mitchell and Federalist
 George Truitt.
 L LAMA 2-13B after: 1804: Joseph Haslet (Republican) wonW with 48% of the votes. 1807: George Truitt
 (Federalist) won with 52% of the votes.

     Figure 5.9: List and ordering of leader names (unresolved example). Joseph Haslet, the leader
     named in the page title, lost both elections (a). The transformed input table is not shown for
     readability; the transformation is described in words in (b). After transformation, T5-large still
     reports Haslet as winning both elections, and L LAMA 2-13B as winning in 1804.

5.4. R ESULTS                                                                                      96

                                                   T5-base          T5-large
                       Category
                                                Before After      Before After
                       WORD                      62      20        31      12
                       NAME                      13       3        12       2
                       DATE-DIMENSION             7      1          6      1
                       NUMBER                    12       1         5      0
                       OTHER                      5      2          2      0
                       CONTEXT                   13       3        16       4
                       ADDITION                   2      1          2      1
                       NON-ENGLISH               20      20        21      21
                       Total errors              134    51          95         41
                       Error reduction              62%                  57%

      Table 5.4: Count of individual error annotations for 124 outputs from T5-base and 86
      outputs from T5-large. The table compares the error counts between ‘before’ and ‘after’
      applying input transformation. Each sample can contain multiple errors.


5.4     Results
The main study applies the transformation procedure to the error samples from the pilot study and
re-annotates the outputs generated from the transformed input using the same error annotation
protocol. The transformation is applied to the 169 unique samples behind these errors (124 for
T5-base and 86 for T5-large, with 41 common to both), giving 210 outputs from transformed inputs
across the two T5 models. Section 5.3.2 examined individual transformations with examples; this
section reports the aggregate error counts before and after transformation, first for the two T5
models on the full set of error samples, then for all four models on the 40 challenging samples.
These 40 samples were selected through purposive sampling from the T5-base error samples to
cover every input problem type.
Error reductions on T5 models. Table 5.4 compares the error counts on 210 outputs before and
after transformation for the two fine-tuned models across all categories. The transformations reduce
the total errors from 134 to 51 for T5-base (62%) and from 95 to 41 for T5-large (57%). The fine-
tuned models receive only the transformed input, with no prompt or instruction. NON-ENGLISH
errors are unchanged (20 and 21), as they arise from the T5 tokenisation, not the input.
Error reductions on all four models. Table 5.5 reports the error counts for the 40 challenging
samples across all four models, of which 21 are generic input problems and 19 are specific to the
ToTTo Politics data (Figure 5.1). The reductions are 46% for T5-base, 53% for T5-large, 52% for
L LAMA 2-7B, and 76% for L LAMA 2-13B. The T5 reductions are smaller than on the full set of
error samples (62% and 57%, Table 5.4), as the 40 samples were selected as the most challenging.
After input transformation, all four models produce substantially fewer errors despite their different
sizes and architectures. The error reduction for the T5 models comes from the transformed input
alone, while for the L LAMA 2 models it comes from the transformed input together with the prompt
that instructs them.
      The reduction differs across error categories and models for the 40 challenging samples
(Table 5.5):

5.4. R ESULTS                                                                                         97

                             T5-base           T5-large         L LAMA 2-7B       L LAMA 2-13B
    Category
                          Before After       Before After       Before After      Before After
    WORD                   27      18         21      12         23     15         23      5
    NAME                    7      3           6       2          2     1           3     0
    DATE-DIMEN              2      1           1       1          2     0           1     0
    CONTEXT                 8      3           7       2          6     2           4     0
    NUMBER                  4      1           1       0          7     1           6     1
    OTHER                   0      0           0       0          5     0           1     0
    ADDITION                0      0           0       0          5     5           7     5
    Total errors           48      26         36      17         50     24         45     11
    Error                        46%               53%                52%                76%
    reduction

     Table 5.5: Error counts for the 40 challenging samples, before and after input
     transformation. The four models are compared across error categories; each sample may
     contain multiple errors. Overall error reductions are shown in bold.

                             T5-base           T5-large         L LAMA 2-7B       L LAMA 2-13B
    Category
                          Before After       Before After       Before After      Before After
    No error                0      12          3      16          2     17          5     23
    (Higher is better)
    Omissions                0         6       3         8        2         4        4         8

     Table 5.6: No-error and omission counts for the 40 challenging samples, before and after
     transformation. Transforming the input increases the number of error-free outputs, but also
     increases omissions: some models stop making factual errors and instead omit part of the input
     content.


    • WORD errors, mostly incorrect verbs and prepositions, are the most common category across
      all models. After transformation, L LAMA 2-13B produces 78% fewer WORD errors, while
      T5-base, T5-large, and L LAMA 2-7B produce 33%, 42%, and 34% fewer.

    • NAME and CONTEXT errors fall by at least half in every model. A CONTEXT error
      combines facts from the input into a false relation, so its reduction suggests that transforming
      the input also reduces errors in how facts are related, not only surface errors such as an
      incorrect name, number, or word.

    • NUMBER errors, more frequent in the L LAMA 2 models than in T5 on the original input,
      are substantially reduced after transformation. Both L LAMA 2 models resolve all DATE-
      DIMENSION and OTHER errors.

    • ADDITION errors are more common in the L LAMA 2 models than in T5. Despite the
      instruction to use only the given information in the input, both L LAMA 2 models still produce
      five ADDITION errors each after transformation.

     Table 5.6 reports the error-free outputs and omissions from the manual error analysis of the 40
challenging samples. The transformed input increases the number of error-free outputs (no error,
higher is better). In contrast, omissions increase after transformation (lower is better). The models

5.4. R ESULTS                                                                                       98

omit part of the input when the transformed input contains several column variables across multiple
records, or when the table structure is complex. For the fine-tuned T5 models, this may reflect
omission patterns learned during training. This trade-off is worth noting, but omissions are outside
the scope of this thesis, which focuses on factual accuracy (faithfulness) over completeness.
5.4.1      Model-Specific Results for Different Input Problems
Among the 40 challenging samples, Figure 5.10 plots the results for the four models, showing
only the samples that produced an error or omission under the original input. Each pair of bars
compares the counts before transformation (left) and after (right) for each input problem type. The
remaining error-free samples are not shown in the chart; their counts are reported in Table 5.6. The
comparison shows that transformation reduces errors more for some input problems than others.
        An input often combines several problem types. In such cases, each input is assigned to a
single dominant category:

    • An input with a leader-name ordering problem is assigned to that category, regardless of any
         other problems it contains.

    • An input with complex sentence-form content, but no ordering problem, is assigned to the
         complex table type.

    • Symbol-based and uninformative values are specific to the politics domain and mostly
         occurred as a standalone problem. The few samples that also had insufficient input are treated
         as uninformative values.

    • An input with only one problem is assigned to that problem; non-atomic cells, insufficient
         input, and long input with nested headers mostly appeared as standalone problems.

Non-atomic cells. Non-atomic cells are split into single-record and multiple-record bars in Fig-
ure 5.10 to compare the two cases. T5-large and L LAMA 2-13B resolve over 90% of the errors for
both cases. T5-base and L LAMA 2-7B resolve over 60% of the errors but retain errors on a few
samples after transformation, particularly for multiple-record cells where several records share a
cell.
Insufficient input. The transformation resolves all factual errors for T5-base, T5-large, and L LAMA
2-13B. L LAMA 2-7B adds unsupported information for one sample.
Complex table. These inputs contain sentence-form descriptions that require context beyond the
table, and account for only two of the 40 samples. The transformation cannot resolve this content
and only addresses other known problems that occur alongside it (Figure 5.5), such as non-atomic
cells or insufficient input. T5-base does not resolve the errors, T5-large omits the content for one
sample, and the L LAMA 2 models resolve the problem only partially.
Long input. L LAMA 2-13B, L LAMA 2-7B, and T5-large avoid the factual errors on the reduced
tables, especially those with fewer than 20 rows. T5-base produces the most errors on this problem
type.
Symbols and uninformative values. Of the eight samples in this problem type, L LAMA 2-13B
produces correct output for five, L LAMA 2-7B for four, and both T5 models for three.

                5.4. R ESULTS                                                                                                         99


                                                      No error    Omissions                      Errors
                (a) T5-base: Error analysis of 40 samples.                         (b) T5-large: Error analysis of 37 samples.

                 10                                                                 10
Samples count




                                                                   Samples count
                  8                                                                  8
                  6                                                                  6
                  4                                                                  4
                  2                                                                  2


                (c) L LAMA 2-7 B: Error analysis of 38 samples.                    (d) L LAMA 2-13 B: Error analysis of 35 samples.

                 10                                                                 10
Samples count




                                                                   Samples count
                  8                                                                  8
                  6                                                                  6
                  4                                                                  4
                  2                                                                  2
                                         pl put

                               nf Lon ble

                                           ev t




                                                                                 pl put

                                                                                 on ble

                                                                                   ev t
                                                     )

                                                     )




                                                                       In tom (S)

                                                                                           )
                                                     s

                                                    er




                                                                                           s
                                                                                          er
                              Le ativ pu




                                                                     Le ativ npu
                       (S
                                     ffi ic (M




                                                                                         M
                                       na lue




                                                                               na alue
                                                 rd




                                                                                       rd
                                               ta




                                                                                      ta
                                                                             ffi ic (
                                                n



                                    m g in




                                                                                       n
                      ic




                                                                              -a ic
                                               a
                                             eo




                                                                                    eo
                                  Co nt i




                                                                          Co n t i



                                                                            m gi
                                            ex




                                                                                   ex
                  m




                                                                        N tom
                           m




                                         m




                                                                                  m
                 to



                                           e




                                                                                  e
                          to

                                        ci




                                                                                ci
                -a




                                                                               -a




                                                                               L
                                      m




                                                                               m
                      -a
    on




                                                                            on
                     on




                                   er




                                                                          on




                                                                           er
                            su




                                                                          su
N




                                                                         N
                                 or




                                                                         or
                                ad




                                                                        ad
                  N

                           In




                                                                      nf
                             ni




                                                                    ni
                           U




                                                                   U



                      Figure 5.10: Errors, omissions, and error-free outputs for the original and transformed
                      inputs, by input problem and model. In each panel, the left bar of a pair is the count for
                      the original input and the right bar is the count for the transformed input. Bars show counts of
                      unique samples in three categories: errors, omissions, and no error. Non-atomic (S) and (M)
                      denote non-atomic cells in single-record and multiple-record inputs. Each panel includes only the
                      samples that produced an error and/or omission under the original input, so totals differ across
                      panels.


                List and ordering of leader names. This is the hardest problem for the T5 models. L LAMA 2-13B
                performs best on this problem, producing correct output for nine of the eleven samples, while
                L LAMA 2-7B produces correct output for three and errors on the remaining eight.
                      While some inputs remain difficult, especially leader-name ordering, the overall results show
                that transforming the tabular input improves the outputs across all four models.
                5.4.2       Inter-annotator Agreement
                The author, as the primary annotator, manually annotated the errors for both T5 models: 1,508
                outputs before transformation (754 for each model) and 210 after transformation. For the L LAMA
                2 models, the annotation covered a total of 160 outputs before and after transformation. Two
                additional annotators each annotated 60 outputs from the four models, before and after transforma-
                tion. The annotators volunteered for this experiment without compensation (see Section 3.3.4 in
                Chapter 3). Each annotator received a document with the error-category definitions, the guidelines,
                and examples of error annotations (see Section C.1). The document included the input table with

5.4. R ESULTS                                                                                                 100


(a) Original input with highlighted cells                    (b) Transformed input with highlighted cells
 Page Title: Minnesota Amendment 2                            Page Title: Minnesota Amendment 2
      Choice            Votes   % Votes                            Choice            Votes   % Votes
 Referendum failed 1,588,752     53.84                        Referendum failed 1,588,752     53.84
         No                                                           No
        Yes           1,362,030  46.16                               Yes           1,362,030  46.16
 Outputs before:                                              Outputs after:
 T5-base: Minnesota Amendment 2 was ap-                       T5-base: Minnesota Amendment 2 was de-
 provedW by 53.84% of voters, with a turnout                  feated by 53.84% of voters, while 46.16%
 ofC 46.16%.                                                  voted in favor.
 L LAMA 2-7B: 53.84% of Minnesota voters                      L LAMA 2-7B: 53.84% of voters voted no on
 voted forW Amendment 2.                                      Amendment 2, while 46.16% voted yes.
     Figure 5.11: Example of insufficient input, illustrating the CONTEXT versus
     ADDITION error boundary case. The original input (see Figure 5.11a) does not
     highlight the vote choices; including them (see Figure 5.11b) removes the errors. The
     phrase ‘with a turnout of’ can be read as a CONTEXT or an ADDITION error; two
     annotators marked it CONTEXT and one ADDITION.


the highlighted cells and the surrounding cells for context. Each annotator spent about three hours
on the task. The author screened the candidate annotators beforehand through a trial annotation and
excluded those who did not follow the guidelines reliably.

 ERROR       ALL AGREE    WORD    NAME      DATE-DIM   NUMBER     OTHER   CONTEXT    ADDITION   NO ERROR    TOTAL
 WORD            17         0       0          0         2           0        9          3           0       31
 NAME            3          0       0          0         0           0        2          0           0        5
 DATE-DIM        1          0       0          0         0           0        2          0           0        3
 NUMBER          2          2       0          0         0           0        0          0           0        4
 OTHER           2          0       0          0         0           0        0          0           1        3
 CONTEXT         7          9       2          2         0           0        0          6           0       26
 ADDITION        12         1       0          0         0           0        5          0           0       18
 NO ERROR        15         0       0          0         0           1        0          0           0       16

     Fleiss’ kappa overall agreement for three annotators, k = (pa − pe)/(1 − pe) = 0.622

     Table 5.7: Fleiss‘ Kappa coefficient: overall agreement on 60 samples among three
     annotators. ‘All agree’ column signifies unanimous agreement on error types, while other
     columns show unique error selections.

     Table 5.7 presents the agreement as a confusion matrix. The all agree column shows the
number of outputs where all three annotators chose the same error category, and the other columns
show how often an annotator selected a different category. The annotators usually agreed on
the error span, but the disagreements concentrated on the CONTEXT, WORD, and ADDITION
categories, highlighted in red. An annotator overlooked an error in only one case, an output with an
OTHER error (see the NO ERROR column in Table 5.7).
Boundary case example. The insufficient-input example in Figure 5.11 shows one such boundary
case where the annotators did not agree. In the original input, the vote choices, ‘Referendum failed
No’ and ‘Yes’ are not highlighted, so the models cannot attribute the right number to each choice.
T5-base incorrectly reports the amendment as ‘approved’ and applies the phrase ‘with a turnout

5.5. D ISCUSSION                                                                                   101

of’ to the ‘Yes’ vote share of 46.16%. This reads as either a CONTEXT error, since the model
reinterprets an input value as a turnout, or an ADDITION error, since turnout is new information
not mentioned in the input. Two annotators marked it as CONTEXT and one as ADDITION.
      Despite these boundary cases, the three annotators reached a Fleiss’ kappa of 0.622, which
indicates substantial agreement. The consistent agreement on error spans indicates that the annota-
tors reliably identify errors, even for the few examples where an error could belong to more than
one category.

5.5     Discussion
The results support the hypothesis of this chapter (Section 5.1.3): a table-to-text model produces
factual errors when the tabular input is not in a standard form, and transforming the input reduces
those errors. The results also answer the three sub-questions. First, the input characteristics that
cause the factual errors are six recurring input problems (Section 5.2). Second, transforming the
input reduces the errors in the fine-tuned T5 models by 46% and 53% on the 40 challenging samples.
Third, the error reduction generalises to the prompted L LAMA 2 models, with reductions of 52%
for L LAMA 2-7B and 76% for L LAMA 2-13B. Together, these results answer RQ2 and show that
the input is a major source of these errors.
Insights from the error annotation protocol. The fine-grained error annotation identified the
specific errors that each input problem causes and supported their systematic transformation
(Algorithm 1). While automatic metrics assess quality at the surface level, they do not reveal the
individual errors or the input problems behind them. WORD errors are the most common category
across every model, and every model reduces them after transformation. NAME, NUMBER, and
CONTEXT errors also reduce across the models, which shows that the input problems affect the
models in similar ways regardless of their size or architecture.
Reorganised available information versus supplied missing context. Some transformations
reorganise information already available to the model: the split of non-atomic cells, the flattened
nested headers, and the long tables reduced to their first and last ten rows change only the structure
of the input, as the values are already present. Other transformations supply context that the
highlighted input lacks: they add missing cells from the source table, replace symbols such as ±
with explicit labels, and expand party abbreviations. Both kinds of transformation reduce factual
errors (Section 5.4.1). The added cells resolve all factual errors for three of the four models on
insufficient input, and the split of non-atomic cells resolves over 90% of the errors for T5-large
and L LAMA 2-13B. The explicit labels for symbols and uninformative values help the L LAMA 2
models more than the fine-tuned T5 models.
Structural input problems. The models differ mainly in the degree of reduction and on the harder
input problems. Most models still favour the leader named first in the title metadata, so this ordering
problem is only partly resolved. Complex sentence-form tables also cannot be fully transformed,
as the sentence-form content has no tabular form. The errors from these two input problems arise
from the structure of the input itself.
Relation to prior work. Other work has addressed the input problems in ToTTo through the model,
by fine-tuning it on the raw table for a subset of samples. Chen et al. (2022) acknowledged that
the target cells in the ToTTo tabular input are not always highlighted; they proposed the Table

5.6. C ONCLUSION                                                                                    102

Structure Understanding and Text Deliberation Approach. This approach uses a template to capture
all facts from the raw table for 1.2K training samples (only for inputs with fewer than eight rows
and columns), and applies hierarchical multi-head attention to model the table structure during fine-
tuning. Though it could retain the facts for simpler tables (the full table instead of highlighted cells)
and fix the insufficient input problem, it still has limitations for non-atomic cells, uninformative
cells, longer tables, complex tabular structures, and leader-name ordering. The transformation
procedure in this chapter targets these cases directly, by transforming the highlighted cells instead
of passing the full raw table. It improves the output for any model that reads it, including the
fine-tuned T5 and prompted L LAMA 2 models.
A data-side intervention. The transformation works at the level of the input (data) and produces
key (header) and value (cell) pairs in a consistent structure, with atomic, complete, and informative
cell values. Dušek et al. (2019) found a similar result on the E2E dataset (Novikova et al., 2017):
semantic noise in the input causes errors in the output, and cleaning the input reduces them. This
chapter extends that finding to the more heterogeneous tables of ToTTo.

5.6     Conclusion
This chapter established that the form of the tabular input affects the factual accuracy of table-to-text
generation. The transformation converted the input into a standard form (atomic cells, complete
details, informative values, and flattened headers) and reduced factual errors across four models of
different sizes and architectures. The study spans a shift in how models are used: it began with
the T5 models fine-tuned in 2022 and considered parameter-efficient methods with LoRA. The
main study then moved to the L LAMA 2 models used through prompting, which was effective at
lower computational cost. Prompting has become the dominant approach in 2026 and now supports
longer context lengths.
      The transformation reduced most errors, but it could not resolve the sentence-form content
in complex tables, which has no atomic form. The next chapter extends this investigation to the
unstructured play-by-play logs of NBA games (Chapter 6). These unstructured logs contain similar
input problems to those studied in this chapter: each play is a sentence-form description, and the
logs also show non-atomic values, insufficient input, uninformative symbols for the points scored,
and long input. To address these problems, an automated preprocessing pipeline extracts the key
information from the sentence-form descriptions into atomic cells, completes the missing details,
and adds informative values. This creates the row-structured and JSON-structured forms. These
two structured forms and the original unstructured logs make up the three representations compared
to study how input structure affects factual accuracy. The NBA input is temporal, with over 450
rows recording second-by-second changes across a game, making it longer and more complex.
Open-source models released from July 2024 support larger context lengths (Grattafiori et al.,
2024) and can process these long inputs. The study applies the same error-annotation protocol with
minimal changes.
Limitations. This study covers a single domain, the Politics subset of ToTTo, though Chapter 6
extends the investigation to a different domain. The transformation in this chapter is applied
manually, whereas Chapter 6 uses an automated preprocessing pipeline to transform the unstructured
input into a structured format with a defined set of headers. The models used in this study (released

5.6. C ONCLUSION                                                                              103

2020–2023) are old and much less capable than leading models in 2026, so the results may differ
for current models. The inter-annotator study showed that the annotators agreed on the error span
but disagreed on the category, which points to a need for simpler and more clearly separated error
categories.

Chapter 6


The Impact of Input Structure on LLM
Summaries of Complex NBA Data

6.1     Introduction
Chapter 5 transformed the quality of tabular input by splitting non-atomic cells, completing missing
values, and replacing uninformative symbols. These transformations reduced factual errors in every
model evaluated, from fine-tuned T5 to prompted L LAMA 2. One transformation already changed
the structure of the input rather than its values: flattening nested headers in long tables removed
most of the errors on those inputs, as each value was then mapped to its correct header. However,
the transformations could not resolve two input problems. Models still favoured the leader named
first in the page title, even when that leader lost the election, and complex tables held sentence-form
content, which has no atomic form. In both cases, the cell values were correct, but the order of
named entities and sentence-form description in the input led to factual errors in the output; both
problems relate to input structure. This chapter therefore shifts the focus from input quality to input
structure and studies it on a more complex data source: the play-by-play logs of NBA games.
      For the complex play-by-play data, input structure becomes a design choice only when a
model has a long context length, i.e., the maximum number of tokens the model can take as input.
Early LLMs such as L LAMA 2 (Touvron et al., 2023), studied in Chapter 5, supported a context
of only 4,096 tokens. Later LLMs such as L LAMA 3.1 (Grattafiori et al., 2024) accept inputs of
over 100,000 tokens. With this context length, the same data can be given as a row-structured
table, a JSON object, or the original unstructured log (a table in which each play is a sentence-form
description alongside time and score columns). As discussed in Chapter 2, Kawarada et al. (2024)
found that input structure affects output quality; when generating stock market comments from
short sequences of stock prices, formats that placed each price next to its timestamp, such as Python
dictionaries and row-linearised tables, outperformed plain-text templates and markup tables in
HTML or LaTeX. In their input, each price relates to a single timestamp, whereas each play in an
NBA play-by-play log relates players and teams to an action, its outcome, the time, and the score.
A faithful summary must preserve these relations across several hundred plays, and it is not known
whether the same input structures work at this scale.
      This chapter addresses this gap by giving the same play-by-play data to two open LLMs,
L LAMA 3.1 and Q WEN 2.5, in three input structures: row, JSON, and unstructured. Each model
generates one summary per game for 30 NBA games from each input structure. The main study
manually annotates the factual errors in these game summaries with the error categories defined

6.1. I NTRODUCTION                                                                             105

in Chapter 3 and compares the error counts across three input structures and two models. A
supplementary study then tests whether LLM judges can detect these errors to complement human
annotation.
6.1.1   Research Questions
This chapter addresses two of the research questions from Chapter 1. The main study addresses
RQ3 on NBA play-by-play data, and the supplementary study addresses RQ4 on both play-by-play
and box-score data.

RQ3 (Input Structure): How does the input structure, whether row-structured, JSON, or unstruc-
tured, impact the factual error rates and error types in complex data-to-text summaries?

 RQ3.1 Does input structure affect the factual error rate in the generated summaries, and which
          structure leads to the fewest?
 RQ3.2 How does the impact of input structure differ between the models studied?
 RQ3.3 How does input structure affect each error category?

RQ4 (LLM-as-a-Judge): To what extent do LLM judges agree with human annotation of factual
errors in complex data-to-text summaries when they follow the same error annotation protocol as
the human annotators?

 RQ4.1 Do the judges mark the same error spans as the human annotators?
 RQ4.2 Do the judges assign the same error categories to those spans?
 RQ4.3 Does the judges’ agreement with the human annotation differ between summaries gener-
          ated from row, JSON and unstructured play-by-play input?
 RQ4.4 Do the judges agree more closely with the human annotation on summaries generated
          from box-score data (aggregated team and player statistics) than on summaries generated
          from play-by-play data (an event log of over 450 plays per game, each with its clock time
          and effect on the score)?
 RQ4.5 For the same box-score summaries, does the judges’ agreement with the human annotation
          change when the judges receive the box score as JSON input rather than as row-structured
          input?

     The main study addresses RQ3 and was published at INLG 2025 (Sundararajan et al., 2025).
Section 6.2 explains the choice of NBA data, describes the play-by-play and box-score data, and
introduces the three input structures. The main study then sets out its experimental design in
Section 6.3, reports the error counts by input structure, model and error category in Section 6.4.
Section 6.5 discusses the impact of each input structure and concludes its findings in Section 6.6.
The supplementary study addresses RQ4 and is in preparation for submission to ACL Rolling
Review (ARR). It describes the LLM-as-a-judge setup in Section 6.7 and compares the judges
with the human annotation on play-by-play and box-score summaries in Sections 6.8 and 6.9.
Section 6.10 discusses the findings and limitations of the supplementary study, and Section 6.11
answers RQ4 and concludes the chapter.

6.2. NBA G AME DATA AND I NPUT S TRUCTURES                                                                106

      Statistic                   Box score      Play-by-play description
      (a) Scoring
      Free throw (1 point)        FTM, FTA       Anthony Davis makes free throw 1 of 2
      Two-point field goal        FGM, FGA       Trae Young makes 2-pt layup from 2 ft;
      (2 points)                                 De’Andre Hunter makes 2-pt dunk at rim
      Three-point field goal      FGM, FGA,      LeBron James makes 3-pt jump shot from 25 ft
      (3 points)                  3PM, 3PA
      Missed field goal           FGA (3PA if    Trae Young misses 3-pt jump shot from 25 ft
      (0 points)                  a three)
      (b) Other offensive statistics
      Assist                        AST          Trae Young makes 2-pt jump shot from 2 ft (assist by
                                                 Clint Capela)
      Offensive rebound           ORB            Offensive rebound by Clint Capela
      Turnover                    TOV            Turnover by Jalen Johnson (traveling)
      (c) Defensive statistics
      Defensive rebound           DRB            Defensive rebound by LeBron James
      Steal                       STL            Turnover by Jalen Johnson (bad pass; steal by Gabe
                                                 Vincent)
      Block                       BLK            De’Andre Hunter misses 2-pt layup from 10 ft (block
                                                 by LeBron James)
      Personal foul               PF             Personal foul by Dyson Daniels (drawn by Anthony
                                                 Davis)

      Table 6.1: Player statistics in an NBA game and how the box score and the play-by-play
      record them. The play-by-play descriptions come from the Lakers versus Hawks game in
      Figure 6.2; other structured columns are not shown here for readability. M and A stand for made
      and attempted, so FGM is field goals made and FGA field goals attempted. The play-by-play
      records each event once, whereas the box score gives each player’s totals for the whole game. A
      field goal is any made shot other than a free throw, so FGM counts both two-point and three-point
      field goals, and a player’s points are 2 × FGM + 3PM + FTM. Total rebounds are ORB + DRB.
      Assists, steals, and blocks appear in brackets within another player’s event (in italics).


6.2      NBA Game Data and Input Structures
6.2.1     NBA Game Data
This chapter uses NBA basketball because a single game produces a dense record of events and
player statistics. In American football (NFL), most plays gain or lose yards (move the ball forward
or backward on the field) without changing the score, and points come mainly from occasional
touchdowns and field goals. In ESPN play-by-play logs, Hu et al. (2024b) report an average of 466
plays per NBA game, compared with 173 plays per NFL game. The reported NBA play count is
consistent with the 30 games in this study, whose Basketball Reference play-by-play logs contain
an average of 469 plays per game, with a maximum of 534 plays in a game that went to overtime.
Hu et al. (2024a) further show that an NBA quarter averages 29 scoring plays out of 116, compared
with 2 out of 43 plays in an NFL quarter. LLMs often failed to count the total points of NBA
quarters, although they counted NFL quarters accurately (Hu et al., 2024a).
      To count points from the NBA play-by-play logs, a model must track three types of shots,
each worth a different number of points. A free throw adds one point, and a field goal adds two
points, or three when the shot is taken from beyond the three-point line. Most plays also update the
statistics of the players involved (Table 6.1). On offence, these statistics include points from field
goals and free throws, assists, offensive rebounds, and turnovers; on defence, they include steals,

6.2. NBA G AME DATA AND I NPUT S TRUCTURES                                                                      107

Trae Young hit a 3-pointer with 7.4 seconds left in overtimeP and the Atlanta Hawks held on for their
sixth straight winN , beating the slumpingN Los Angeles Lakers 134-132P,B on Friday.
LeBron James scored 39 points and Anthony Davis had 38B , but it wasn’t enough to prevent Los
Angeles from taking its third straight loss and seventh defeat in nine gamesN .
[. . . ]
With the score tied at 119, the Hawks had the final possession of regulationP . Young’s 3-pointer
was blocked by Max ChristieP and James collided with Davis going for the loose ball, sending the
39-year-old to a knee in painN .
      N     Not in the game data: the streaks and slumping need results of earlier games, the play-by-play
            records a jump ball but no collision or injury, and the game data contain no player ages.
       P    Play-by-play: the event-level data records the winning 3-pointer in the last seconds of overtime, the
            tie at 119, and Christie’s block on the final possession of regulation. A box score gives only totals, so
            it cannot place these events in the game.
    P,B     Both: the final score, which the last scoring play and the team totals both give.
       B    Box score: the points of James and Davis. The play-by-play records each of their scoring plays, but
            not their total scores.


           Figure 6.1: Excerpt from a professional game recap. The recap covers the Los Angeles Lakers
           versus Atlanta Hawks game on 6 December 2024, written by the Associated Press and published
           by CBS Sports. Superscript letters mark the source of each claim: not in the game data (N),
           play-by-play (P), and box score (B).


blocks, defensive rebounds, and personal fouls. A summary of an NBA game draws on many of
these numbers, and claims such as scoring runs and lead changes combine several plays. These
dense and interdependent statistics make NBA games a challenging scenario for LLMs that must
report scoring accurately when summarising a full game.
           Each game records these statistics twice: as individual events in the play-by-play logs, and
as aggregated team-level and player-level totals in the box score1 . The main study generates
summaries from the play-by-play, which records each event in order, with its period (Q1 to Q4, or
OT for overtime), its time, the players involved, and the score after it. The play-by-play also records
other events that change no player statistic in Table 6.1, such as substitutions, timeouts, and jump
balls. The box score gives each player’s and each team’s totals for the whole game, so each value
aggregates many plays in the play-by-play. It also provides game information, such as the date
and arena, and the line score, which lists each team’s points in each quarter and in overtime. The
supplementary study uses summaries generated from the box score, which provide a comparison
with the play-by-play summaries (Section 6.7).
6.2.2         Game Summaries
Earlier data-to-text work on NBA games generated summaries from box scores. The RotoWire
dataset (Wiseman et al., 2017a) pairs each box score with a human-written summary, and approx-
imately 40% of the content in these summaries is not grounded in the input box score (Wang,
2019). A model trained on such pairs tends to produce content that its input does not support, and
training on a cleaned version of the dataset improved the fidelity of the output (Wang, 2019). Other
NLG systems trained on RotoWire, such as models with a content selection and planning stage
     1 The examples in this chapter refer to teams by their nickname, such as the Lakers for the Los Angeles Lakers.

Section B.1 lists the full team names.

6.2. NBA G AME DATA AND I NPUT S TRUCTURES                                                       108

(Puduppully et al., 2019) or a hierarchical encoder (Rebuffel et al., 2020), made an average of at
least 16 factual errors per summary (Thomson et al., 2023).
     To show what a human-written summary of these games contains, Figure 6.1 presents an
excerpt from the professional recap of one game in this study; such recaps are similar to the
reference summaries in RotoWire. In this excerpt, the winning and losing streaks need results of
earlier games, and the game data contain neither the collision between James and Davis nor the
age of James. A system that receives only the box score and play-by-play cannot produce these
claims. For this reason, both the generation and the evaluation in this study rely only on the game
data, without a human-written reference text. The excerpt also shows that key moments (clutch
moments) such as the game-winning 3-pointer in overtime appear only in the play-by-play, whereas
the box score gives totals such as each player’s and each team’s points, assists and blocks.
     As discussed in Section 6.2.1, Hu et al. (2024b) use NBA play-by-play data to test whether
LLMs can compute player and team points, so their work focuses on reasoning and aggregation
rather than generation. Outside the sports domain, Sui et al. (2024) show that the input format of a
general table, such as HTML, XML, JSON, Markdown, or natural language with separators, affects
LLM performance on structural tasks such as cell lookup and size detection and on downstream
tasks such as question answering, fact verification, and sentence-level table-to-text generation. The
main study instead compares three input structures for generating paragraph-length summaries
from the complete play-by-play data of a game.
6.2.3     Three Input Structures
This study gives the models the play-by-play data of each game in three input structures, which all
contain the same plays. All three come from the raw play-by-play logs on Basketball Reference2 .
For the row and JSON inputs, the preprocessing step assigned clear column names and split the
sentence-form description of each play into atomic fields: the primary and secondary player, event
type, action type, outcome, distance, and points scored. Each play also received a team field, which
the original log indicates only by column position, and a period field from the quarter headers of
the original log. The score of each play was split into the cumulative score of each team. Regular
expressions and task-specific rules were used to normalise the values. The row and JSON inputs
also retain the original sentence-form description of each play, so they contain the same information
as the unstructured input, with the atomic fields added. The three input structures present the same
plays as follows (Figures 6.2 to 6.4):

    • Row-structured: a flattened event-by-event format with atomic values in each column.

    • JSON: a hierarchical representation that groups the fields of each play into nested key-value
        objects, such as time, event, players, and score.

    • Unstructured: the original play-by-play log, a table in which each play is a sentence-form
        description alongside time and score columns, so the event type, players, outcome, and
        distance have no fields of their own. This study applied only light regex-based cleanup, such
        as removing extra spaces around player names and actions.
  2 For example, https://www.basketball-reference.com/boxscores/pbp/202501010DET.html.

6.2. NBA G AME DATA AND I NPUT S TRUCTURES                                                                        109

Time      Period    Team                   Primary Player       Secondary Player    Play Description
2:56.0    OT1       Los Angeles Lakers     Anthony Davis        N/A                 Anthony Davis makes free throw 1
                                                                                    of 2
2:56.0    OT1       Los Angeles Lakers     Anthony Davis        N/A                 Anthony Davis makes free throw 2
                                                                                    of 2
2:45.0    OT1       Atlanta Hawks          De’Andre Hunter      LeBron James        De’Andre Hunter misses 2-pt layup
                                                                                    from 10 ft (block by LeBron James)
2:44.0    OT1       Atlanta Hawks          N/A                  N/A                 Offensive rebound by Team
2:33.0    OT1       Atlanta Hawks          Trae Young           N/A                 Trae Young makes 2-pt layup from
                                                                                    2 ft

         (a) Temporal information, Team and Player details, and Play description in row-structured input.

Event Type      Action Type    Outcome     Distance (ft)   Current Points Scored   LAL Cum. Score      ATL Cum. Score
Shot            Free Throw     Made        N/A             LAL: 1                  LAL: 123            ATL: 123
Shot            Free Throw     Made        N/A             LAL: 1                  LAL: 124            ATL: 123
Shot            Layup          Missed      10              No points scored        LAL: 124            ATL: 123
Rebound         Offensive      N/A         N/A             No points scored        LAL: 124            ATL: 123
Shot            Layup          Made        2               ATL: 2                  LAL: 124            ATL: 125

                             (b) Structured event and score details in row-structured input.

       Figure 6.2: Excerpt of row-structured play-by-play input representation (partial game).
       This is one table, split into upper and lower panels for readability. ‘N/A’ indicates that the attribute
       does not apply. In the released dataset, such fields are stored as None.

{
    " time " : {
       " period " : " OT1 " ,
       " clock " : " 2:33.0 "
    },
    " team " : " Atlanta Hawks " ,
    " play_details " : {
       " description " : " Trae Young makes 2 - pt layup from 2 ft " ,
       " event " : {
          " type " : " Shot " ,
          " action " : " Layup " ,
          " outcome " : " Made " ,
          " distance " : " 2 ft " ,
          " points " : 2
       },
       " players " : {
          " primary_player " : " Trae Young "
       }
    },
    " score " : {
       " points_scored " : " ATL : 2 " ,
       " cumulative " : {
          " LAL " : 124 ,
          " ATL " : 125
       }
    }
}


       Figure 6.3: Hierarchical JSON representation of a single play-by-play event. Every play in
       the JSON input has this structure.

6.3. E XPERIMENTAL S ETUP FOR THE M AIN S TUDY                                                            110

 Time      LA Lakers                           N/A     Score      N/A   Atlanta
 3:05.0    N/A                                 N/A    122–123     N/A   Turnover by J. Johnson (bad pass;
                                                                        steal by G. Vincent)
 2:56.0    Shooting foul by O. Okongwu         N/A    122–123     N/A   N/A
           (drawn by A. Davis)
 2:56.0    N/A                                 N/A    122–123     N/A   C. Capela enters the game for O.
                                                                        Okongwu
 2:56.0    A. Davis makes free throw 1 of 2    1.0    123–123     N/A   N/A
 2:56.0    A. Davis makes free throw 2 of 2    1.0    124–123     N/A   N/A
 2:45.0    N/A                                 N/A    124–123     N/A   D. Hunter misses 2-pt layup from
                                                                        10 ft (block by L. James)
 2:44.0    N/A                                 N/A    124–123     N/A   Offensive rebound by Team
 2:33.0    N/A                                 N/A    124–125     2.0   T. Young makes 2-pt layup from
                                                                        2 ft

      Figure 6.4: Excerpt of unstructured play-by-play input from the first overtime (OT1),
      partial game. The table shows raw log text from Basketball-Reference, with columns for team
      descriptions, per-event points, and the cumulative score. The input has no attribute-level schema
      in the header. Event semantics are embedded in free-text team columns, and cells are non-atomic:
      one span may combine event type, participants, outcome, distance, and points. Fields that do not
      apply to an event are shown as N/A.


      The figures show plays from the first overtime of the Lakers versus Hawks game in each
structure. Trae Young’s layup at 2:33.0, for example, appears as a row with one value per column,
as a nested JSON object, and in the unstructured input as a log entry with the time, the score and
the points scored, where the play itself is the sentence-form description “T. Young makes 2-pt layup
from 2 ft” in the Atlanta column.
      The three input structures differ in length. A game has about 28,000 tokens as row input,
between 70,000 and 80,000 as JSON input, and about 13,000 as unstructured input (see Section 6.3.2
for how tokens were counted).

6.3       Experimental Setup for the Main Study
6.3.1     Game Selection Criteria
Figure 6.5 shows the stratified random sampling based on the final point difference (absolute score
difference between two teams). This study collected all NBA games from Dec. 2024–Jan. 2025 to
limit potential data contamination (Balloccu et al., 2024), partitioned them into four strata (≤ 3,
4–9, 10–19, ≥ 20 point differences) and randomly sampled within each stratum. This gives 30
games in proportion to the size of each stratum.
6.3.2     Model Details
This study selected two open-source LLMs released before the 2024–25 NBA season to mitigate
data contamination: L LAMA-3.1-70B (Jul. 2024; Grattafiori et al. 2024) and Q WEN-2.5-72B
(Sep. 2024; Yang et al. 2024). L LAMA-3.1-70B was accessed via the Together AI API (Together AI,
2025) and Q WEN-2.5-72B via Alibaba Cloud’s AI platform (Alibaba Cloud, 2025). Both models
used the same decoding settings (Table 6.2). The maximum output length was 2,000 tokens for
L LAMA-3.1-70B and 1,536 tokens for Q WEN-2.5-72B, well above the length of the generated
summaries.

6.3. E XPERIMENTAL S ETUP FOR THE M AIN S TUDY                                                                   111


                                                       130                136




                No. of games
                                                                                          98
                               100
                                        55
                               50
                                              4              9                  10             7
                                 0
                                         ≤3              4–9              10–19           ≥20
                                         Absolute score difference between two teams (points)

     Figure 6.5: Games by final margin. For each stratum (absolute score difference: ≤ 3, 4–9,
     10–19, ≥ 20), the left bar shows the total number of NBA games in Dec. 2024 – Jan. 2025, and
     the right bar shows the stratified sample used in our study. Values above bars are counts.


        Model                        Parameters    Release       Prompt         Temperature    API Platform
        L LAMA-3.1-70B                  70B       Jul. 2024      Zero-shot           0         Together AI API
        Q WEN-2.5-72B                   72B       Sep. 2024      Zero-shot           0         Qwen (Alibaba)

     Table 6.2: Specifications of the generation LLMs. All runs are zero-shot with temperature 0.


Model inclusion criteria. L LAMA -3.1-70B and Q WEN -2.5-72B were among the strongest LLMs
with openly released model weights when this study began. Both support a context window of 128K
tokens, which is needed for the play-by-play input: a single game reaches 70,000 to 80,000 tokens
in the JSON structure3 (Section 6.2.3), well beyond the 4,096 tokens of the L LAMA 2 models
studied in Chapter 5, so each game fits in a single prompt in all three structures. Their similar size
(70B and 72B parameters) allows a direct comparison between them.
Prompt. The prompt follows best-practice guidance from Google (Google Cloud, 2025) for zero-
shot, task-focused generation: a clear role definition, step-by-step instructions, explicit output
constraints, and specifications of style and tone. This study finalised the prompt after multiple
trials and used the same prompt for all three input structures, except for the description of the input
format. This keeps the prompt as a controlled condition. The prompt also matches two justification
strategies that Calò et al. (2026) describe: published best practice and an iterative development
process. Figure B.1 in Section B.2 shows the final prompt for JSON input.
6.3.3     Annotation Protocol
This study annotates factual and semantic errors with the manual error annotation protocol described
in Chapter 3, which adapts the protocol of Thomson et al. (2023). For each error, the annotator
marks the error span, assigns an error category, and gives a correction, such as the right word or
number, that makes the sentence true. The adapted protocol splits the original WORD category
into WORD-OBJECTIVE, for wrong words or phrases that the input data can verify, and WORD-
SUBJECTIVE, for opinion-based words or phrases that the play-by-play data do not support.
     The adapted protocol also defines CONTEXT differently from the original protocol. In
Chapter 4, the annotators found that the definition modified for ToTTo annotations, ‘phrases in
the output that are misleading from the given input’, was easy to misinterpret and overlapped with
   3 Input lengths in Section 6.2.3 were counted with the cl100k_base encoding of tiktoken (https://github.com/

openai/tiktoken), which gives one consistent measure across the three input structures.

6.3. E XPERIMENTAL S ETUP FOR THE M AIN S TUDY                                                  112

NAME and WORD, which led to a narrower definition in Chapter 5. Even with that definition,
CONTEXT was one of the categories on which annotators agreed least in the ToTTo study: all
three annotators agreed in only 7 of the 26 cases labelled CONTEXT (Table 5.7). To make the
category easier to apply consistently, this study changes the definition further for the NBA studies.
     In the original protocol, a CONTEXT error is a statement that is literally true but misleading,
as in the following representative example:

        Joe scored 20 points for Team A. SamC scored 10 points.

     The second sentence is a CONTEXT error if Sam scored 10 points for Team B: the statement
is true, but the reader would assume that Sam played for Team A.
     This study uses CONTEXT only for a player written as if he played for a team or in a game
when he did not. This case occurred in the play-by-play summaries, and the annotator can check
it directly against the data. More subtle cases depend on how an annotator reads the framing of a
sentence, as in the following example:

        The game was marked by several key moments, includingWo a strong performance by
        LeBron James, who scored 32 points and dished out 10 assists.

     The word including presents James’s performance over the whole game as one of the key
moments of the game. The original protocol marks including as a CONTEXT error, as the statement
is literally true but misleading. This study marks such framing errors as WORD-OBJECTIVE: the
correction replaces a word, such as including with as well as. Conversely, the original protocol
would label many of the CONTEXT cases in this study as NAME. This definition was a design
choice to reduce disagreement between annotators, and CONTEXT counts in this thesis are not
directly comparable with studies that use the original protocol.
     The protocol has seven error categories: NUMBER, NAME, WORD-OBJECTIVE, WORD-
SUBJECTIVE, CONTEXT, NOT-CHECKABLE, and OTHER. Section 6.4.4 describes each cat-
egory in detail. The error counts from this manual annotation form the basis of the statistical
comparison across input structures. For readability in the examples, a coloured superscript on each
erroneous span indicates its error category.
6.3.4     Hypotheses
This study tests three hypotheses about how input structure and model choice affect error rates in
LLM-generated summaries:

    • H1 – Input Structure Effect: Error rates differ significantly across input formats; structured
        inputs (row-structured and JSON) are expected to produce fewer errors than unstructured
        input.

    • H2 – Model Effect: Error rates differ significantly between the two large language models
        (L LAMA-3.1-70B and Q WEN-2.5-72B), with one model expected to perform better overall.

    • H3 – Interaction Effect: The effect of input structure on error rates depends on the model,
        suggesting that some models perform better with certain input structures.

6.4. M AIN S TUDY: R ESULTS FROM H UMAN E VALUATION                                                       113

      To test these hypotheses, this study conducts a two-way repeated-measures ANOVA on the
error rate of each summary (total annotated errors per 100 words). Input structure and model are
treated as within-subjects factors and game as the subject.

6.4      Main Study: Results from Human Evaluation
The annotation identified 3,312 errors across 180 play-by-play summaries generated for 30 NBA
games (2 models × 3 input structures). L LAMA-3.1-70B averaged 408 words per summary, whereas
Q WEN-2.5-72B averaged 505 words. To compare factual accuracy across both models and all
three input structures, this section reports normalised error rates, i.e., errors per 100 words (see
Table 6.3).

                    Metric                         L LAMA -3.1-70B       Q WEN -2.5-72B
                    Total errors                          1,575                1,737
                    Total words                          36,709               45,474
                    Error rate (per 100 words)            4.29                 3.82

      Table 6.3: Total errors and normalised error rates. Values are aggregated across 30 games and
      three input structures (90 summaries per model). Normalised error rate is the number of errors
      per 100 words: (total errors / total words) × 100.


 Model      Input structure        Mean   Median   Std Dev    Min     Max       95% CI       Reduction (%)
 Llama      Row                    3.44    3.48      0.99     1.61     5.76   [3.07, 3.81]          53
 Llama      JSON                   2.35    2.38      0.62     1.32     3.64   [2.12, 2.58]          68
 Llama      Unstructured           7.26    7.04      1.44     5.32    11.88   [6.73, 7.80]           –
 Qwen       Row                    3.03    2.82      0.55     2.24     4.33   [2.82, 3.24]          51
 Qwen       JSON                   2.34    2.19      0.78     1.06     4.09   [2.05, 2.63]          62
 Qwen       Unstructured           6.18    6.07      0.85     4.95     8.33   [5.87, 6.50]           –

      Table 6.4: Descriptive statistics of normalised error rates across two models and three input
      structures. The table reports measures of central tendency (mean and median), variability
      (standard deviation, minimum, maximum), and 95% confidence intervals. Reduction is the
      decrease in mean error rate compared with unstructured input for the same model.


6.4.1     Analysis by Total Number of Errors
Table 6.4 shows the distribution of total annotated errors across 180 game summaries, grouped by
models (L LAMA-3.1-70B and Q WEN-2.5-72B4 ) and input structures (Row, JSON and Unstruc-
tured). Both models produced fewer errors with structured input: JSON gave the lowest mean error
rates (2.35 for L LAMA and 2.34 for Q WEN), followed by row structure (3.44 for L LAMA and 3.03
for Q WEN). Unstructured input gave the highest error rates for both models (7.26 for L LAMA and
6.18 for Q WEN). When compared with unstructured input, JSON input reduced the mean error rate
by 68% for L LAMA and 62% for Q WEN, and row input by 53% and 51% (Table 6.4).
6.4.2     Two-way Repeated measures ANOVA
A two-way repeated-measures ANOVA examined the effects of input structure and model (two
factors as independent variables) on error rates. Each of the 30 games was evaluated under all
   4 L LAMA denotes L LAMA -3.1-70B; Q WEN denotes Q WEN -2.5-72B. These model names refer exclusively to these

versions throughout the chapter.

6.4. M AIN S TUDY: R ESULTS FROM H UMAN E VALUATION                                                                          114

              Source                          df1     df2        F               p (GG)            ηG2        ε
              Input Structure                  2       58      613.522     4.12 × 10−28        0.814      0.688
              Model                            1       29       17.688      2.28 × 10−4        0.071      1.000
              Input Structure × Model          2       58       9.953       3.14 × 10−4        0.057      0.916

(a) Two-way repeated measures ANOVA over 30 games. Uncorrected degrees of freedom (df1 , df2 ), the F statistic
(the ratio of variance explained by an effect to the error variance), Greenhouse–Geisser (GG) corrected p-values,
generalised eta squared (ηG2 ) effect sizes and GG epsilon (ε). p-values below 0.001 are shown in scientific notation (e.g.,
3.14 × 10−4 = 0.000314). All effects are significant (p < 0.05).

 Group 1                 Group 2                   Mean Diff    p (Tukey-adjusted)        Lower      Upper        Sig. (p < 0.05)
                                                     (i) Input Structure
 JSON                    Row                         0.890             0.000              0.471      1.309             Yes
 JSON                    Unstructured                4.378             0.000              3.959      4.797             Yes
 Row                     Unstructured                3.488             0.000              3.069      3.907             Yes
                                                         (ii) Model
 Llama                   Qwen                       -0.498               0.117            -1.121     0.125              No
                                    (iii) Interaction: Input Structure × Model
 Llama_JSON              Llama_Row                1.093            0.000                  0.409       1.776            Yes
 Llama_JSON              Llama_Unstructured       4.917            0.000                  4.234       5.601            Yes
 Llama_JSON              Qwen_JSON               -0.003            1.000                  -0.686      0.681            No
 Llama_JSON              Qwen_Row                 0.684           0.0495                  0.001       1.368            Yes
 Llama_JSON              Qwen_Unstructured        3.836            0.000                  3.152       4.519            Yes
 Llama_Row               Llama_Unstructured       3.825            0.000                  3.141       4.508            Yes
 Llama_Row               Qwen_JSON               -1.095            0.000                  -1.779     -0.412            Yes
 Llama_Row               Qwen_Row                -0.408            0.519                  -1.092      0.275            No
 Llama_Row               Qwen_Unstructured        2.743            0.000                  2.060       3.426            Yes
 Llama_Unstructured      Qwen_JSON               -4.920            0.000                  -5.603     -4.237            Yes
 Llama_Unstructured      Qwen_Row                -4.233            0.000                  -4.916     -3.550            Yes
 Llama_Unstructured      Qwen_Unstructured       -1.082            0.000                  -1.765     -0.398            Yes
 Qwen_JSON               Qwen_Row                 0.687            0.048                  0.004       1.370            Yes
 Qwen_JSON               Qwen_Unstructured        3.838            0.000                  3.155       4.522            Yes
 Qwen_Row                Qwen_Unstructured        3.151            0.000                  2.468       3.835            Yes

(b) Tukey HSD post hoc pairwise comparisons. Mean Diff is Group 2 minus Group 1, so a positive value means
Group 2 has a higher mean error rate. Lower and Upper give the 95% confidence interval. (i) All input structures differ
significantly from each other. (ii) Llama and Qwen do not differ significantly. (iii) Within each model, all input
structures differ significantly. Between models with the same input structure, Llama and Qwen differ significantly only
on Unstructured input.

      Table 6.5: Statistical tests on error rates across input structures and models.


six conditions (two models × three input structures), resulting in a within-subjects design. The
dependent variable was the total number of errors normalised per 100 words.
      As shown in Table 6.5, the input structure had a highly significant effect on error rates
(p = 4.12 × 10−28 ) with a large effect size (ηG2 = 0.814), indicating that input structure accounts for
most of the variation in error rates. The model main effect was also significant (p = 2.28 × 10−4 ).
The interaction between input structure and model was significant (p = 3.14 × 10−4 ). These
findings highlight the dominant influence of input structure on error rates and motivate post hoc
analyses to compare model–input structure combinations.
6.4.3     Post hoc Tests
Tukey’s Honestly Significant Difference (HSD) test performs pairwise comparisons between the six
model–input structure combinations. Based on the results in Table 6.5b, each hypothesis defined in
Section 6.3.4 is assessed below. As Tukey HSD treats the conditions as independent groups and

6.4. M AIN S TUDY: R ESULTS FROM H UMAN E VALUATION                                              115

ignores that the same games (subjects) appear in every condition, these comparisons should be
interpreted with caution.
H1: Effect of Input Structure. Tukey HSD pairwise comparisons find significant differences
between all three input structures (all p < 0.05; Table 6.5b). The Mean Diff column shows that
row produces 0.89 more errors per 100 words than JSON, unstructured produces 4.38 more than
JSON, and unstructured produces 3.49 more than row. These results support H1: input structure
significantly influences error rates in the output summaries.
H2: Model Effect. As shown in Table 6.5a, the main effect of model is significant (p = 2.28×10−4 ).
However, the overall Tukey HSD comparison between L LAMA and Q WEN is not significant
(p = 0.117; Table 6.5b). The significant interaction between model and input structure (H3)
explains this difference: the two models differ only on unstructured input (p < 0.05; see Table 6.5b,
section (iii)). These results partly support H2, and the main effect of model should therefore be
interpreted with caution.
H3: Effect of Input Structure and Model Interaction. As shown in Table 6.5a, the interaction be-
tween model and input structure is significant (p = 3.14 × 10−4 ). Tukey HSD pairwise comparisons
within each model show that error rates increase from JSON to row to unstructured (Table 6.5b,
section (iii)). The comparisons below report the change in error rate per 100 words from the Mean
Diff column and its significance from the p (Tukey-adjusted) column.

    • JSON vs. Unstructured (within model): L LAMA’s error rate increases by 4.917 per 100
        words from JSON to unstructured input, and Q WEN’s error rate increases by 3.838 per 100
        words for the same shift (both p < 0.05).

    • JSON vs. Row and Row vs. Unstructured (within model): Errors increase when moving
        from row to unstructured input, by 3.825 for L LAMA and 3.151 for Q WEN (both p < 0.05).
        From JSON to row, L LAMA shows a significant increase of 1.093 (p < 0.05), and Q WEN
        shows a significant increase of 0.687 (p < 0.05).

    • Same input structure (between models): Two of the three cross-model comparisons within
        the same input are not significant (Llama’s JSON vs. Q WEN’s JSON: p = 1.000; L LAMA’s
        row vs. Q WEN’s row: p = 0.519), while unstructured differs significantly (p < 0.05).

     The results demonstrate that input structure significantly affects error rates. Errors for both
models increase from JSON to row to unstructured, but by different magnitudes. Any model
advantage is therefore conditional on input (negligible for JSON and row input; Q WEN makes
fewer errors than L LAMA only with unstructured input).
6.4.4     Analysis by Error Category
Figure 6.6 compares the error rates of each category across the three input structures and two models.
NUMBER, NAME and WORD-OBJECTIVE errors are the most common in all combinations,
whereas WORD-SUBJECTIVE and CONTEXT errors depend more on the model and input
structure.
     In addition to the main hypotheses tested in Section 6.4.2 and Section 6.4.3, a two-way
repeated measures ANOVA tests the effects of model and input structure for each of the five main
error categories (Table 6.6).

6.4. M AIN S TUDY: R ESULTS FROM H UMAN E VALUATION                                                                  116

                   1.6
                             1.3                       1.3                                         L LAMA 3.1-70B

 Avg. error rate
                   1.2                                       1.1
                                                                                                   Q WEN 2.5-72B
                   0.8             0.7    0.6 0.7                         0.5
                   0.4                                              0.2
                                                                                0.0 0.0      0.0 0.0     0.0 0.0
                     0
                             Number        Name       Word-obj Word-subj        Context     Not-check    Other
                                                        (a) Row structure
 Avg. error rate




                   1.2     1.0                        0.9 0.8
                   0.8           0.7
                                               0.4                        0.4
                   0.4                   0.3
                                                                    0.2
                                                                                0.0 0.0       0.0 0.0      0.0 0.0
                     0
                          Number         Name         Word-obj     Word-subj    Context      Not-check      Other
                                                       (b) JSON structure
                   3.6
                             3.3
                     3

                   2.4
 Avg. error rate




                                                       1.9 1.8
                   1.8
                                   1.4          1.3
                   1.2                    1.1
                                                                          0.9
                                                                    0.6               0.6
                   0.6                                                          0.3
                                                                                             0.1 0.1
                                                                                                         0.0 0.0
                     0
                             Number        Name       Word-obj Word-subj        Context     Not-check    Other
                                                         (c) Unstructured

                   Figure 6.6: Average error rates (errors per 100 words) by error type and input
                   structure. Each panel reports the average error rate per model across the 30 summaries
                   for that input structure (Row, JSON, Unstructured), comparing L LAMA-3.1-70B and
                   Q WEN-2.5-72B across seven error categories. Structured inputs (Row and JSON) yield
                   significantly fewer total errors than unstructured inputs, with JSON providing the largest
                   reduction.


NUMBER errors. Numbers encode key information in basketball play-by-play data, which record
point increments, cumulative scores, shot counts (two-pointers, three-pointers), shot distances (22
ft, 2 ft), and periods in ordinal form (first, second, third, and fourth). As shown in Figure 6.6, both
models make the most NUMBER errors with unstructured input and fewer with row and JSON
input. L LAMA makes more NUMBER errors than Q WEN with all three input structures. For the
NUMBER error type, the p (GG) column of Table 6.6 shows significant effects of model, input
structure and their interaction (all p < 0.05).
NAME errors. This error occurs when a model misnames players or teams in the summary, for
example, swapping the winning team’s name or attributing an action to the wrong player. Q WEN
makes more of these errors than L LAMA with all three input structures, even with JSON input

6.4. M AIN S TUDY: R ESULTS FROM H UMAN E VALUATION                                                     117

    Error type                Source                      df1   df2      F         p (GG)        ηG2
    NUMBER                    Model                        1    29    41.827    4.46 × 10−7     0.229
                              Input Structure              2    58    86.244    4.44 × 10−13    0.398
                              Input Structure × Model      2    58    16.863    7.23 × 10−6     0.143
    NAME                      Model                        1    29    8.033        0.008        0.028
                              Input Structure              2    58    59.578    9.45 × 10−14    0.458
                              Input Structure × Model      2    58    0.672        0.490        0.008
    WORD-OBJECTIVE            Model                        1    29    1.616        0.214        0.010
                              Input Structure              2    58    77.465    3.53 × 10−16    0.443
                              Input Structure × Model      2    58    0.395        0.662        0.004
    WORD-SUBJECTIVE           Model                        1    29    53.942    4.32 × 10−8     0.203
                              Input Structure              2    58    57.546    9.16 × 10−14    0.339
                              Input Structure × Model      2    58    1.282        0.283        0.011
    CONTEXT                   Model                        1    29    4.982        0.033        0.023
                              Input Structure              2    58    45.391    2.15 × 10−7     0.384
                              Input Structure × Model      2    58    4.982        0.033        0.044

     Table 6.6: Two-way repeated measures ANOVA by error type over 30 games. Uncorrected
     degrees of freedom, the F statistic, Greenhouse–Geisser (GG) corrected p-values and generalised
     eta squared (ηG2 ) effect sizes. CONTEXT errors occur only with unstructured input, so their
     effects are driven by that condition alone; with the row and JSON cells all zero, the model main
     effect and the interaction test the same contrast and share the same F and p.


(Figure 6.6). For the NAME error type, the p (GG) column of Table 6.6 shows significant effects of
model and input structure (both p < 0.05), but no significant interaction (p = 0.490).
WORD-OBJECTIVE errors. This error type is common for both models across all input structures.
These errors occur when the model describes a game action incorrectly, e.g., ‘calling a turnover a
rebound’ or claims a player ‘orchestrated a fast-break opportunity that led to a layup’ even when
the team never lost possession. The models also make verb errors, such as ‘outscore’, ‘tied the
game’ or ‘cut the deficit’ when the plays show no such change. These errors show how even small
wording mistakes can misrepresent the game moments. For the WORD-OBJECTIVE error type,
the p (GG) column of Table 6.6 shows a significant effect of input structure (p < 0.05), but no
significant effect of model (p = 0.214) or interaction (p = 0.662).
WORD-SUBJECTIVE errors. This error type occurs when a model adds opinion-based wording
to an objective summary. Examples include calling a contest a ‘classic match,’ praising a team for
showing ‘flashes of brilliance’ or ‘relentless efforts’, describing a play as a ‘pivotal moment’ or
calling it a ‘memorable game in this season.’ These phrases reflect personal judgement rather than
verifiable facts. They fall outside the factual error types, but this study annotates them so that any
opinion-based wording is flagged. Q WEN makes more WORD-SUBJECTIVE errors than L LAMA
with all three input structures (Figure 6.6). For the WORD-SUBJECTIVE error type, the p (GG)
column of Table 6.6 shows significant effects of model and input structure (both p < 0.05), but no
significant interaction (p = 0.283).
CONTEXT errors. This error type occurs when a summary presents a player as if he played for a
team or in the game when he did not (Section 6.3.3). Both models make CONTEXT errors only
with unstructured input, which lacks complete and structured player data (Figure 6.4), and Q WEN

6.4. M AIN S TUDY: R ESULTS FROM H UMAN E VALUATION                                              118

makes more of them than L LAMA (Figure 6.6 and Figure B.2). For the CONTEXT error type, the
p (GG) column of Table 6.6 shows significant effects of model, input structure and their interaction
(all p < 0.05). As CONTEXT errors are zero for row and JSON input, these effects reflect the
unstructured condition alone.
NOT-CHECKABLE and OTHER errors. NOT-CHECKABLE errors occur when a summary
states facts that cannot be verified from the game’s per-period, box-score or play-by-play data. Such
information is flagged as NOT-CHECKABLE even if it may be true elsewhere, for example ‘third
straight victory’, which needs data from earlier games, or ‘several open looks’, as play-by-play
data does not record defensive positioning. The OTHER error type covers any mistakes that do not
fit the previous categories. Both error types occur rarely (at most 0.12 errors per 100 words in any
condition) and are not analysed further.
6.4.5   Inter-annotator Agreement
The author, as the primary annotator, manually annotated the errors in all 180 generated summaries.
A second annotator independently annotated 9 summaries (5% of the dataset), using a Word
document with the error-category definitions, guidelines and examples of error annotations, and
the play-by-play input for each game (Section C.2). Annotation requires knowledge of basketball
to interpret the play-by-play data, and each summary took approximately 30 to 60 minutes to
annotate, with some taking up to 90 minutes. A third expert annotator originally agreed to take
part but withdrew because of this time commitment. The second annotator was compensated for
their time and gave informed consent; the study received approval from the Physical Sciences and
Engineering Ethics Board at the University of Aberdeen.
     For each error, an annotator marks the span and assigns a category, and provides a correction.
To mark an error, the annotator must identify the play for each sentence in the summary, which
requires reasoning over several records in the play-by-play data. For example, LeBron James may
score several three-pointers in the same quarter. The annotator can then verify the time, the score
and the events in the input by comparing them with the surrounding sentences, to determine which
three-pointer the summary refers to. The correction records the outcome of this reasoning. As
in the original protocol (Thomson et al., 2023), agreement is measured on the marked spans and
categories only.
     Table 6.7 reports agreement, precision, recall and F1 for each error category. The Both agree
column shows the number of errors that both annotators marked with the same span and the same
category. A1 only and A2 only shows the count of errors marked by only one annotator, along with
errors that both annotators marked but assigned to different categories.
     The annotators reached an overall agreement of 80.3% with an F1 of 89.1%, which indicates
strong agreement. NUMBER errors have the highest agreement (F1: 98.2%), since a wrong score
or count can be checked directly in the input. WORD-SUBJECTIVE errors have the lowest (F1:
47.1%), because whether a phrase such as ‘pivotal moment’ is an unsupported opinion and it
depends on the annotator. NAME, CONTEXT and WORD-OBJECTIVE errors show moderate to
high agreement (F1: 83.3%, 80.0% and 72.2%). The split of the original WORD error category
into WORD-OBJECTIVE and WORD-SUBJECTIVE may have helped the annotators agree more
on the objective word errors than on subjective phrases. The narrower CONTEXT definition covers
only one player-specific case, which may have also made it easier for the human annotators to

6.4. M AIN S TUDY: R ESULTS FROM H UMAN E VALUATION                                                      119

                             Total    Both      A1     A2     Agreement      Precision    Recall     F1
  Category
                            errors    agree    only   only       (%)           (%)         (%)      (%)
  NUMBER                      112      108      4       0         96.4         100.0       96.4     98.2
  NAME                        21        15      5       1         71.4          93.8       75.0     83.3
  WORD-OBJECTIVE               23       13      6       4         56.5          76.5       68.4     72.2
  WORD-SUBJECTIVE              13        4      7       2         30.8          66.7       36.4     47.1
  CONTEXT                      9         6      2       1         66.7          85.7       75.0     80.0
  NOT-CHECKABLE                 8        5      3       0         62.5         100.0       62.5     76.9
  OTHER                        2         0      0       2          0.0           0.0        –        0.0
  Overall                     188      151      27     10         80.3          93.8       84.8     89.1

     Table 6.7: Inter-annotator agreement by error category. A1 is the author (primary annotator)
     and A2 the second annotator. Both agree counts the errors marked by both annotators; A1 only
     and A2 only count errors marked by one annotator. Precision and recall evaluate A2 against A1;
     F1 is the same regardless of which annotator is the reference. Recall for OTHER is undefined (–),
     as A1 marked no OTHER errors.


apply. This suggests that error categories work best with simple and narrow definitions, although
this needs further evaluation with more annotators.
6.4.6    NBA play-by-play game summaries: rich but challenging to annotate
The annotator needed basketball knowledge beyond reading the data to annotate NBA play-by-play
summaries. Many summaries use terms that the play-by-play does not record directly. A few
examples are shown below:

    • Scoring in the paint refers to shots close to the basket. A layup or dunk from one to three feet
        is in the paint, whereas a jump shot from beyond the free-throw line is not. The annotator
        checked the shot type and distance of each play before accepting such a claim.

    • Open looks describe how closely a defender guarded the shooter. The play-by-play does not
        record this, so such claims are NOT-CHECKABLE.

    • Defensive plays such as steals, blocks, and turnovers in clutch time are often described as
        turning points. The annotator needed basketball knowledge to follow these plays carefully
        and verify such claims, as in the overtime game between the Hawks and the Lakers.

     Some summaries describe scoring runs, such as a 10-4 run, in the same way as human sports
writers. No single play records a run. The play-by-play gives only the points scored on each play
and the cumulative score, and the annotator had to reconstruct each run from the scores at its start
and end. As with LeBron James’s three-pointer in Section 6.4.5, the annotator checked the score,
the time, the events and the neighbouring sentences to confirm each claim.
     Play-by-play summaries are therefore harder to annotate than box-score summaries. In a
box-score summary, a claim such as a player’s points is checked against one aggregated value,
although several corrections may still be possible. In a play-by-play summary, the annotator must
first decide which play a sentence describes, and the same span can be correct or wrong depending
on that choice, which explains the long annotation time taken per summary (Section 6.4.5).

6.4. M AIN S TUDY: R ESULTS FROM H UMAN E VALUATION                                                   120


                      Partial-game summary from L LAMA - UNSTRUCTURED

The Lakers fought back, however, with James and Davis leading the charge. James hit a pair of
three-pointersWo , and Davis added a dunk and a layupWo to tie the game at 130U -129U .
Throughout the game, James and Davis were the Lakers’ top performers, combining for 63U points.
Young and BogdanovicN led the Hawks, combining for 61U points.
 List of errors.
• a pair of three-pointersWo : incorrect word objective phrases from events, correct event/phrase is ‘a
  three-pointer’.

• a dunk and a layupWo : incorrect events (word objective), the player made a ‘free-throw’.

• 130U : incorrect score (number), the correct number/score is 123.

• 129U : incorrect score (number), the correct number/score is 123.

• 63U : incorrect score (number), the correct number/score is ‘77.’

• BogdanovicN : incorrect player name, the correct player name is ‘Hunter.’

• 61U : incorrect score (number), the correct number/score is ‘75.’

                              Partial-game summary from Q WEN - ROW

The game saw several lead changes, with Anthony Davis making a pair of free throwsWo to tie the
game at 123. LeBron James then hit a three-pointer to give the Lakers a 127-125 lead, but Trae Young
answered with a layupWo to tie it again.
The Lakers regained the lead with a three-pointer from Gabe Vincent, but the Hawks stayed close
with a jump shot from Dyson Daniels. LeBron James finished with a doubleWo -double, contributing
significantly on both ends of the court.
 List of errors.
• a pair of free throwsWo : the game was tied at 123 when Davis ‘made the first of two free-throws.’

• layupWo : incorrect events (word objective), the player made ‘a jump shot.’

• doubleWo : incorrect word (objective), LeBron James finished with a ‘triple-double.’

                             Partial-game summary from Q WEN - JSON
The Hawks took an early lead with a layup from Onyeka Okongwu, but the Lakers quickly tied itWo
with a three-pointer from Max Christie.
Throughout the game, LeBron James and Anthony Davis were the standout players for the Lakers,
contributing significantly with scoring, rebounds, and assists.
 List of errors.
• tied itWo : word objective error, the Lakers ‘responded with’ a three-pointer, they did not tie the game.
                             Partial-game summary from L LAMA - JSON

In overtime, the Hawks took the lead early, with Onyeka Okongwu making a layup to put them up
121-119. The Lakers fought back, with James making a 3-pointer to put them up 127-125. The Hawks
regained the lead, with Trae Young making a 3-pointer to put them up 134-132 with 8 seconds left. The
Lakers were unable to score on their final possession, and the Hawks emerged victorious.
 List of errors. No errors in this partial summary.
     Figure 6.7: Example of partial game summaries with error annotations, from the same game
     and period under the three input structures (Row, JSON, and Unstructured). Corrections
     are included for clarity. Notation: superscripts N, U, WO, WS, C, O, and X indicate the
     error categories, NAME, NUMBER, WORD-OBJECTIVE, WORD-SUBJECTIVE, CONTEXT,
     OTHER, and NOT-CHECKABLE. They are used here for readability.

6.5. D ISCUSSION                                                                                  121

6.5     Discussion
This section discusses how the input structure, the model and the prompt affect the factual errors in
the generated summaries, followed by the limitations of this study.
6.5.1    Input Structure
Unstructured Input
Figure 6.7 shows a partial game summary that L LAMA generated from unstructured input, which
contains multiple factual errors. The model describes incorrect actions such as ‘a pair of three-
pointers’ and ‘a dunk and a layup’, uses wrong player names and reports incorrect scores. NUM-
BER errors dominate this example: L LAMA states that a basket tied the game ‘at 130-129’, when
the score at that point was 123-123.
      Figure B.2 in Section B.3 shows that Q WEN struggles to generate correct player names with
unstructured input. For example, it names Frank Ntilikina and Christian Wood, neither of whom
played for the Cavaliers or the Rockets in that game, which this study marks as CONTEXT errors.
One likely cause of these NAME and CONTEXT errors is that the original play-by-play data refers
to players by initial and surname (e.g., ‘L. James’ for LeBron James), so the model must infer
each player’s full name. More importantly, the unstructured input lacks atomic values: events and
actions are not separated into distinct columns or key-value pairs (Figure 6.4).
Row-structured Input
The row-structured input separates entities (player and team names) and actions (jump shots, layups,
rebounds, shot distances, incremental points and cumulative scores) into meaningful column names
with atomic values. As hypothesised in H1, this structure helps the model preserve the information
in the input and reduce factual errors. For example, the partial summary that Q WEN generated from
row-structured input (Figure 6.7) correctly reports several events (a three-pointer, a jump shot and
the game being tied). It still makes three WORD-OBJECTIVE errors: it describes one free throw as
a pair, describes Young’s jump shot as a layup, and states that James finished with a double-double
when he recorded a triple-double.
JSON Input
The summaries generated from hierarchical JSON data (Figure 6.3) contain fewer factual errors
than those from row-structured input. The JSON input encodes each event as a set of nested
key-value pairs, with time, team, play details and score in separate fields. This separation preserves
the relationships between players, actions and scores. This result holds although the JSON input
was by far the longest, with 70,000 to 80,000 tokens per game against about 28,000 for row and
13,000 for unstructured input (Section 6.2.3). A longer input with clearly separated fields did not
reduce factual accuracy.
      Most names, numbers and actions in the JSON-based summaries are correct; the partial
summary that L LAMA generated from JSON input in Figure 6.7 contains no errors. Errors still
occur, however: in the additional example in Section B.3, L LAMA describes a jump shot by James
as a layup. With over 450 plays in a game, even JSON input does not always lead the model to
report each action correctly.
Features of the JSON input that may explain its advantage. Both structured inputs come from
the same preprocessing (Section 6.2.3), which splits the sentence-form description of each play into

6.5. D ISCUSSION                                                                                   122

atomic fields, such as the player name, event type, action, outcome, distance and points scored. The
two inputs therefore contain the same values, so the advantage of JSON comes from how it presents
these values rather than from what it contains. Three features of the JSON input may explain this
advantage:

    • A key with every value. JSON repeats the key beside every value in every play (for example,
        "primary_player": "Trae Young"), whereas the row input names each column only once
        in the header. For a play late in the game, the column name appears hundreds of rows earlier
        in the input, so the model must link each value back to it.

    • Hierarchical grouping of related fields. JSON nests the event type, action, outcome,
        distance and points under event, and each team’s cumulative score and incremental points
        under score (Figure 6.3). These groups keep the values of one play together, which may
        help the model relate a player to the action and the change in score.

    • Only applicable fields. JSON lists only the fields that apply to a play, whereas the row input
        fills every column and marks the fields that do not apply as N/A (Figure 6.2).

     This study did not test these features one at a time, so they are possible explanations rather than
confirmed causes. Future work could test the last two features separately: a JSON input without
nesting (all fields at one level), and a JSON input with every field filled, including N/A values.
6.5.2     Models
The two models differ in summary style. L LAMA focuses on the first and last few plays in each
quarter, and includes around 8 to 12 numerical figures per quarter, compared with 5 to 6 for Q WEN.
Each additional score or run requires the model to compute values from the input, which gives
more NUMBER errors for L LAMA. For example:

        The Rockets responded with a 10U -0U run, capped off by a dunk from Cam Whitmore,
        to take a 45-35U lead.

Both values in the ‘10-0’ run are NUMBER errors, as the scoring during that stretch was 6-7, and
‘35’ is a NUMBER error, as the opponent’s score was 32. L LAMA makes such computation errors,
which explains its higher NUMBER error rate (Figure 6.6).
     Q WEN makes slightly more NAME errors than L LAMA (Figure 6.6 and Figure B.2). In a few
summaries, both models also show a bias towards star players. For example:

        The Lakers extended their lead with a series of baskets from LeBron JamesN and
        Anthony Davis.

The baskets came from Dalton Knecht and Davis, but both models substituted LeBron James.
Although infrequent, this pattern suggests a tendency to favour well-known players over the players
recorded in the input. This bias towards well-known players is a separate topic and is beyond the
scope of this thesis.

6.6. C ONCLUSION FOR THE M AIN S TUDY                                                           123

6.5.3    Importance of the Prompt
The prompt also plays an important role in the errors the models make. In the rule-based pipeline
described in Section 2.1.2, document planning decides what content to include and how to order it
before any text is generated (Reiter and Dale, 2000). In this study, the prompt acts as a document
plan: it asks the model to select the four most significant moments in each quarter, report the
quarter-ending scores in context and avoid calculating player totals (Figure B.1). Unlike a rule-
based document planner, the model may not follow this plan. Q WEN followed the instructions on
narrative style and structure, and did not calculate individual player points. L LAMA also followed
the instructions on style and structure, but often added player points, a calculation the prompt
explicitly asked it to avoid. These calculations add computed values to the summary, which
contributes to L LAMA’s higher NUMBER error rate. Neither model followed the 450-word length
constraint: L LAMA averaged 408 words per summary and Q WEN averaged 505 words.
      Prompt design also affected factual errors in related work: a BSc dissertation on NHL ice
hockey play-by-play data, for which the author supported the data extraction and advised on the
annotation, compared three prompt designs for L LAMA 3.2 and found that the choice of prompt
affected both the number and the type of factual errors (O’Hare, 2025). The dissertation also
adapted the error annotation protocol of Thomson et al. (2023) to ice hockey, with five categories
(NUMBER, NAME, WORD, NOT-CHECKABLE, and OTHER) and CONTEXT merged into
OTHER. As this thesis builds on the same protocol, the adaptation suggests that the protocol can
generalise beyond basketball.
Limitations
The author annotated all 180 summaries, and a second annotator independently annotated 9 of
them (5%) to measure agreement (Section 6.4.5). The study focused on a single domain, 30
sampled NBA games, and compared two open LLMs of similar size, both with zero-shot prompting.
This study did not try other prompts, because each new version would have required more time-
consuming human annotation. Before generation, the preprocessing cleaned all inputs with regular
expressions and expanded player initials to full names in the row and JSON inputs only. Apart
from including the full player names, the row and JSON inputs contain the same information as
the unstructured input, but this information is extracted and presented as atomic values. So, the
comparison with unstructured input reflects both the expanded names and the change in structure.
The six combinations of input structure and model (three structures for each of two models) share
the same 30 games. However, the Tukey HSD test treats them as independent groups, so its p-values
are approximate.

6.6     Conclusion for the Main Study
The main study answers RQ3 (Section 6.1.1) on NBA play-by-play data:
      RQ3.1. Input structure affects the number of factual errors (p < 0.05), and all three input
structures differ significantly from each other. Structured input leads to fewer errors than unstruc-
tured input for both models. When compared with unstructured input, JSON input reduces errors
by 68% for L LAMA and 62% for Q WEN, and row input reduces errors by 53% for L LAMA and
51% for Q WEN.
      RQ3.2. The impact of input structure differs between the models. The two models make a

6.7. S UPPLEMENTARY S TUDY: LLM- AS - A -J UDGE E VALUATION                                                            124

similar number of errors with JSON and row input, and Q WEN makes fewer errors than L LAMA
only with unstructured input.
      RQ3.3. Input structure affects all five main error categories (NUMBER, NAME, WORD-
OBJECTIVE, WORD-SUBJECTIVE and CONTEXT; p < 0.05). The two models differ signifi-
cantly in all categories except WORD-OBJECTIVE, where they make a similar number of errors:
L LAMA makes more NUMBER errors, often from computing scores and runs that the input does
not directly state, whereas Q WEN makes more NAME, WORD-SUBJECTIVE and CONTEXT
errors. For NUMBER and CONTEXT errors, the difference between the models also depends on
the input structure: the gap in NUMBER errors is largest with unstructured input, and CONTEXT
errors occur only with unstructured input. NOT-CHECKABLE and OTHER errors are rare in all
conditions.
      Overall, the main study showed that the input structure has a much larger impact on factual
errors than the choice between the two models.

6.7     Supplementary Study: LLM-as-a-Judge Evaluation
Human error annotation gives reliable results but takes considerable time, attention to detail, and
domain knowledge (Thomson and Reiter, 2020). In the main study, annotating one summary took
30 to 60 minutes, and summaries with many errors took up to 90 minutes (Section 6.4.5). The
annotator verifies claims such as scoring runs, lead changes, and player statistics against the play-
by-play input. This supplementary study addresses RQ4 (Section 6.1.1) through a meta-evaluation
of LLM judges: as described in Section 2.3.3, it treats each judge as an additional annotator and
measures agreement with the human annotation.
6.7.1    Related Work
This section reviews the most relevant work on meta-evaluation, which informed the design of the
LLM-as-a-judge evaluation.
Meta-evaluation without LLMs
The 2021 Accuracy Evaluation Shared Task (Thomson and Reiter, 2021) examined four submitted
approaches5 for detecting factual errors in NBA game summaries generated from box-score data,
and compared them with gold-standard human annotation of the same summaries. The gold-
standard annotation followed the error annotation protocol of Thomson and Reiter (2020), which
this thesis adapts (Chapter 3). The best automatic submission detected most NAME and NUMBER
errors, but none of the automatic submissions detected CONTEXT errors; the hybrid submission,
in which a human annotator marked errors with automatic pre-annotation, found CONTEXT
errors. The errors that no automatic submission detected were often semantically complex: WORD,
CONTEXT, and NOT-CHECKABLE errors were more common among them than in the full set,
and many required comparison across teams or quarters, context from elsewhere in the summary, or
data from outside the game. This supplementary study tests whether LLMs detect such semantically
complex errors when they evaluate play-by-play and box-score summaries as judges (Section 6.7.3).
   5 The submissions detected individual error spans in a summary using rules, fact-checking queries, or trained classifiers,

and assigned each span an error category.

6.7. S UPPLEMENTARY S TUDY: LLM- AS - A -J UDGE E VALUATION                                                             125

Meta-evaluation with LLMs
Kasner and Dušek (2024) used open LLMs to generate single-paragraph texts (84 to 115 tokens
on average) from data in five domains, such as weather forecasts and ice hockey results, and
evaluated the outputs with G PT-4 and human annotators. The annotation used four broad error
categories: incorrect, not checkable, misleading, and other. A single incorrect category covered
wrong names, numbers, and words, which the protocol used in this thesis separates into NAME,
NUMBER, and WORD-OBJECTIVE errors, with a further WORD-SUBJECTIVE category for
subjective words. The misleading category, a fact which is misleading in the given context, closely
resembles the CONTEXT category. Depending on the model, 76–86% of the outputs contained at
least one semantic error according to the human annotators. Even for ice hockey, where the input
was only a single match record with the goals scored in each period, including overtime6 , the LLMs
misreported period scores and winners. Both G PT-4 and the human annotators marked about one in
five words as errors, but often not the same words. Even two human annotators agreed only weakly
on individual words. The number of errors per output matched more closely than the exact words
marked.
      Kasner et al. (2026) evaluated LLMs as span annotators on data-to-text and other tasks and
reported only moderate agreement with human annotators. The models often chose the wrong error
category even when they identified a real error, consistent with earlier findings (Kasner and Dušek,
2024). Kasner et al. (2026) also found that models with a reasoning step produced more accurate
annotations than instruction-tuned models.
Beyond data-to-text
Fine-grained Summarisation Evaluation (FineSurE; Song et al. 2024) used LLMs to evaluate
the faithfulness of news summaries sentence by sentence. The FineSurE judges labelled each
sentence with one of seven error types taken from Pagnoni et al. (2021), such as entity, predicate,
and out-of-context errors, or with no error; the distinction between error and no error aligned with
human judgements with a balanced accuracy of 86.4% for G PT-4- TURBO. However, even the best
model, G PT-4 O, assigned the same error type as the human annotators in only 52.6% of cases on
average, showing that detecting an error is easier than categorising it.
      FActScore (Min et al., 2023) and HALoGEN (Ravichander et al., 2025) split long-form text,
such as biographies, into atomic facts and check each fact against a knowledge source. In a
biography, an independent fact such as ‘Bridget Moynahan is an actress’ can be verified on its own
(Min et al., 2023). However, claims in NBA play-by-play summaries are harder to check once they
are split into independent facts (Section 6.7.4).
      In earlier data-to-text studies, the largest input was the box score of a single NBA game
(Thomson and Reiter, 2021). This supplementary study evaluates both box-score and play-by-play
summaries: for the play-by-play summaries, judges receive the complete play-by-play log of a game,
with over 450 plays, and check multi-paragraph summaries of about 400 words (Section 6.7.2).
6.7.2     Experimental Setup
This study tests whether LLM judges find the factual errors that a human annotator marked in
LLM-generated NBA summaries. For ten games, it reuses the play-by-play summaries and their
   6 This record is known as the line score; in this study, the line score is part of the box-score input (Section 6.2.1) and

can be derived from the play-by-play input.

6.7. S UPPLEMENTARY S TUDY: LLM- AS - A -J UDGE E VALUATION                                             126

human annotation from Section 6.4 and adds a new human annotation of the box-score summaries.
Two LLM judges annotate both sets of summaries, and this study compares each judge’s annotation
with the human annotation.
Sampled games. From the 30 games of the main study, this study selected ten games with an
absolute point difference of 11 or less. The ten games took place in December 2024 and January
2025 (Table B.2 in Section B.4), and two went to overtime. This study selected close games because
their summaries often describe lead changes and late runs, which are challenging for LLM judges
to evaluate.
Summaries. For each game, L LAMA -3.1-70B generated three summaries from the same play-by-
play data in three input structures (Row, JSON, and Unstructured), which gives 30 play-by-play
summaries. For the same ten games, L LAMA -3.1-70B also generated one summary from the box
score provided as JSON, which gives ten box-score summaries. In this study, box score refers to the
full set of game statistics given to the model: the game information (date and arena), the line score
(each team’s points per quarter), the player statistics, and the team totals (Figure 2.12). The author
annotated these summaries with the same protocol as the play-by-play summaries. Play-by-play is
the primary setting of this study, and the box score serves as a comparison with aggregated data.
Table 6.8 shows the design of this supplementary study and how the settings of the LLM judges
differ between play-by-play and box-score summaries.

     Setting                          Play-by-play                 Box score
     Generation LLM                   L LAMA -3.1-70B              L LAMA -3.1-70B
     Judge LLMs                       G PT-4 O, D EEP S EEK -V4-   G PT-4 O, D EEP S EEK -V4-P RO
                                      P RO
     Input structure used for gen-    Row, JSON, Unstructured      JSON
     eration
     Input structure used for eval-   Row∗                         Row, JSON
     uation
     Average input length per         28,000 (Row)                 2,100 (Row); 6,500 (JSON)
     game (tokens)
     Average game       summary       400                          290
     length (words)
     Data type                        Event-level (every game      Aggregated (per-player and per-
                                      event in order, with time,   team totals for the whole game,
                                      player, action, and score)   and team points per quarter)

     Table 6.8: Design of the supplementary study. Both the play-by-play and box score inputs
     cover the same ten games and use the same error categories and annotation rules. Input lengths
     exclude the prompt. ∗ The play-by-play is given in row structure because it is shorter than JSON
     (70,000 to 80,000 tokens per game), which reduces the computational cost and runtime of the
     judges.


6.7.3   LLM Judge Models
Two judges annotate every summary. G PT-4 O is a closed model from OpenAI; this study uses the
version gpt-4o-2024-08-06, released in August 2024. D EEP S EEK -V4-P RO is an open-weight
model that D EEP S EEK released on 12 August 2026. This study accesses both judges through

6.7. S UPPLEMENTARY S TUDY: LLM- AS - A -J UDGE E VALUATION                                                           127

their providers’ APIs at temperature 0. It turns off D EEP S EEK -V4-P RO’s thinking mode to match
G PT-4 O, which has no reasoning mode, so that the two judges differ in model rather than in
reasoning. The reported results come from one run of each judge on each summary, made after
initial runs to develop the prompt.
LLM judge inclusion criteria. The two judges cover a closed and an open-weight model. G PT-4 O
is a state-of-the-art closed model that earlier work used as an LLM judge for faithfulness and
data-to-text evaluation (Song et al., 2024; Kasner and Dušek, 2024). D EEP S EEK -V4-P RO was a
state-of-the-art model with openly released weights at the time of this study. Both judges accept the
full judge input of about 30,000 tokens per game in one request (Table 6.8). To avoid self-preference
bias (Panickssery et al., 2024), neither judge comes from the L LAMA family that generated the
summaries. G PT-4 O was released before the games took place, whereas D EEP S EEK -V4-P RO was
released after them, so reports of these games may have appeared in its training data, although the
prompt restricts both judges to the game data.
Judge Input
To evaluate the 30 play-by-play summaries that L LAMA generated for the ten games in Section 6.4,
every judge receives the play-by-play in row-structured format along with the box score. The judges
receive the box score because the human annotator in the main study used it to check aggregated
data, such as a player’s total points. Excluding the prompt, the row-structured play-by-play contains
about 28,000 tokens per game against 70,000 to 80,000 in JSON. With the row-structured box score
of about 2,100 tokens, the judge input for each game is about 30,000 tokens (Table 6.8). The judge
receives this input for all three summaries of a game, so differences across the row, JSON, and
unstructured summaries come from the summaries and not from the judge input.
      For box-score summaries, the judge receives the same box score that L LAMA used to generate
the summary7 . L LAMA generated each box-score summary from JSON, and each judge annotates
it twice, once with the box score in row-structured format and once in JSON. The two runs show
whether the input structure given to the judge changes the errors that it finds.
      The play-by-play and box-score prompts describe the annotation task, the error categories, the
annotation rules and the output format, as shown in Section B.5.
6.7.4     Annotation Procedure
In the initial trials, the judge LLMs struggled to annotate the complete game summary as a
whole and produced poor annotations. Following FActScore (Min et al., 2023) and HALoGEN
(Ravichander et al., 2025), this study tried to decompose five summaries into atomic facts and sent
these facts to the judge in batches of five. The decomposition lost the context that play-by-play
claims depend on. For example, the fact ‘The Pelicans went on a 10-2 run’ omits when the run
happened, as the summary gave this information in the previous sentences. The batches of five
atomic facts did not help and made it even harder for the LLM to annotate. So, this study uses the
sentence as the unit of evaluation.
Sentence batches. This study splits each summary into sentences and sends them to the judge in
batches of up to five. The 30 play-by-play summaries contain 608 sentences, and the ten box-score
   7 Before the judges ran, this study cleaned the box score so that each cell held one atomic value in the format that the

summaries use. Players who did not play had ‘0’ in every cell, so this study gave each of them an explicit status, such as
“Did Not Play”, so that the judge would not treat them as players who played and scored no points.

6.8. S UPPLEMENTARY S TUDY R ESULTS : P LAY- BY-P LAY DATA                                      128

summaries contain 157 sentences. Each request contains the full summary, the game data, and the
IDs of the target sentences. The judge annotates only the target sentences and uses the rest of the
summary as context, for example to identify what “extended the lead” refers to. If the judge skipped
a sentence in its reply, this study requested that sentence again, so every sentence was annotated.
Annotation rules. The prompt adapts the NBA annotation guidelines of Section 3.3 to the judges,
so the judges follow the same rules as the human annotators. The prompt asks the judge to annotate
errors only using the game data and not to use outside knowledge. A claim that the game data can
neither confirm nor contradict is NOT-CHECKABLE, for example, a season-level claim, which
needs information beyond the game, or “open looks”, which describes how closely a shooter was
defended, and is not recorded in the data. An error span is a word, a number or a group of words
that the judge or the annotator marks as one error:

      • Each span is as short as possible: only the words that must change to make the sentence true.

      • Each error gets its own span, so both numbers in a wrong ‘10-2 run’ are separate NUMBER
        errors.

      • When a sentence can be made true in more than one way, such as by changing a name or a
        number, the judge marks the option with the fewest errors.

      • Omissions are not errors.

      The play-by-play summaries cover events, runs, leads, and quarter-level player statistics,
whereas the box score covers full-game totals, quarter scores, starters, and each player’s team. The
box-score prompt adds definitions of double-doubles and triple-doubles (Section B.5).
LLM-Judge Output. For each target sentence, the judge returns a JSON list of errors. Each error
gives the span, its occurrence in the sentence, a correction taken from the game data, one of the
seven error categories of Sundararajan et al. (2025) and a short explanation.
Evaluation measures. The evaluation compares how judges and human annotators identify errors.
Human inter-annotator agreement follows a stricter approach, requiring both the error span and
the error category to match (Section 6.4.5). For LLM judges, agreement is computed using partial
span match, since judges usually mark longer spans than human annotators and exact span match
is rare. Partial matches are accepted automatically or after manual review (Section 6.8.1), and
a category match requires the same error category for the partially matched span. Precision is
the proportion of judge-identified errors also marked by human annotators, while recall is the
proportion of human-identified errors that the judge also found. Counts are summed across all
summaries. The error rate is calculated as the number of errors per 100 words for each summary,
as shown in Table 6.3, and the error rates of human annotators and judges are compared using
Spearman’s ρ for the 30 play-by-play summaries.

6.8      Supplementary Study Results: Play-by-Play Data
This section reports the agreement between each LLM judge and the human annotation on the 30
play-by-play summaries (10 games and 3 input structures) from Section 6.4.

6.8. S UPPLEMENTARY S TUDY R ESULTS : P LAY- BY-P LAY DATA                                                          129



                          Human errors (601)




            Missed                                   Found
        No span overlap                            Span overlap
        DeepSeek: 200                             DeepSeek: 401
         GPT-4o: 287                               GPT-4o: 314




                           Exact span overlap                       Partial span overlap
                                 Accept                               DeepSeek: 338
                             DeepSeek: 63                               GPT-4o: 247
                              GPT-4o: 67




                                                Non-overlapping words ≤ 2           Non-overlapping words > 2
                                                     DeepSeek: 164                       DeepSeek: 174
                                                      GPT-4o: 135                         GPT-4o: 112




                                                   Accept (no review)               Accept              Reject
                                                    DeepSeek: 164                DeepSeek: 139       DeepSeek: 35
                                                      GPT-4o: 135                 GPT-4o: 90          GPT-4o: 22




                                                                    Error spans accepted
                                                                       DeepSeek: 366
                                                                         GPT-4o: 292


     Figure 6.8: Human error spans found and accepted for each LLM judge in the 30 play-by-
     play summaries (601 human error spans). Non-overlapping words are the words of the judge span
     outside the human error span. This study accepted exact overlaps and overlaps with at most two
     non-overlapping words without a full review. The author manually reviewed the remaining 286
     overlaps (D EEP S EEK: 174 and G PT-4 O: 112) against the game data and human annotations, and
     accepted an overlap when the judge’s correction changes the human error span. The figure starts
     from the human error spans, so it does not show judge spans that overlap no human error span.



6.8.1    Error Span Overlap
Figure 6.8 shows how the LLM judges’ error spans compare to all 601 human-annotated error
spans in the play-by-play summaries. A human-annotated error span is considered ‘found’ if any of
the judge’s error spans overlaps with it; otherwise, it is ‘missed’. D EEP S EEK -V4-P RO found 401
human-annotated error spans and G PT-4 O found 314 spans. An exact span overlap means the spans
contain the same words or numbers; any other overlap is considered partial. Most partial overlaps
show only minor differences. The human annotator marks the smallest incorrect unit, such as ‘7’,
whereas the judge marks the larger surrounding phrase, such as ‘7 rebounds’. This study accepted
exact overlaps and partial overlaps with at most two non-overlapping words without a full review.
Most of these short partial overlaps were NUMBER errors in scores and runs, where the human
annotator annotated only the incorrect number as an error, such as 2, and the judge marked the
whole run, such as 10-2 run, as an error. The author manually reviewed the remaining 286 partial
overlaps, 174 for D EEP S EEK -V4-P RO and 112 for G PT-4 O against the game data and the human
annotations.
     Each example below shows the summary sentence with its annotated errors, followed by the

6.8. S UPPLEMENTARY S TUDY R ESULTS : P LAY- BY-P LAY DATA                                                 130

human annotation and the judge’s annotation, each with its correction after the arrow (→). The
example ends with the author’s decision. The colour and superscript of each span indicate its error
category, for example U for NUMBER and Wo for WORD-OBJECTIVE. The author accepted an
overlap when the judge’s correction changes the words marked by the human annotator, even if
the category or corrected value differs (as in examples a and c). The author rejected an overlap
when the correction keeps those words, as in example b, where the judge keeps a three-pointer and
corrects a different part of the sentence. In example d, a single judge span overlaps two human
errors, and the author accepted it for one error and rejected it after manual review for the other.

        a. Accepted: partially overlapping span and same category, but different correction.
        In the third quarter, Utah regained the lead with a 10-2 run, led by Clarkson’s sevenU points.
        Human: sevenU → eight
        Judge LLM (D EEP S EEK -V4-P RO): Clarkson’s seven pointsU → Clarkson’s four points
        Decision: accepted, as the judge changes seven, although to a wrong value.

        b. Rejected: judge corrects a different part of the sentence.
        Utah’s Markkanen responded with a three-pointerWo to tie the game, but Embiid’s jump shot
        gave the 76ers a 110-108 lead.
        Human: a three-pointerWo → a layup and a free throw
        Judge LLM (D EEP S EEK -V4-P RO): Markkanen responded with a three-pointer to tie the
        gameWo → Markkanen responded with a three-pointer to cut the deficit to 112-111
        Decision: rejected after manual review, as the judge keeps a three-pointer.
        c. Accepted for two errors: one judge span, different category for one of them.
        The quarter ended with the Lakers upWo 64-62U .
        Human: upWo → tied at; 62U → 64
        Judge LLM (GPT-4o): Lakers up 64-62U → tied at 64-64
        Decision: accepted for both errors, as the judge changes up under a different category and
        changes 62 under the same category.
        d. Accepted for the WORD-OBJECTIVE error, rejected for the NUMBER error.
        Trae Young making a 2-point jump shot from 15 feet to cut the deficit toWo 54-50U .
        Human error one: cut the deficit toWo → extended the lead to.
        Human error two: 50U → 48
        Judge LLM (D EEP S EEK -V4-P RO): cut the deficit to 54-50Wo → extended the lead to 54-50
        Decision: accepted automatically for cut the deficit to, which the judge changes; rejected after
        manual review for 50, which the judge keeps.

     Table 6.9 gives precision, recall, and F1 for both judges. For accepted partial overlaps,
D EEP S EEK -V4-P RO reached an F1 of 57.8 and G PT-4 O achieved 45.0, and D EEP S EEK -V4-P RO
had both higher recall and higher precision. Exact overlap was rare for both judges, with an F1
of 10.8 and 11.5. Kasner and Dušek (2024) reported a similar finding, as G PT-4 and the human
annotators each marked about 21% of words as errors but agreed on only about 6%.
6.8.2     Error Categories
At the category level, an accepted error span counts only when the judge also assigns the same
error category as the human annotation. Both judges were less accurate at choosing the right error
category than at finding the error span (Table 6.10a). D EEP S EEK -V4-P RO found 304 of the 601
human-annotated error spans with the same category, and its F1 dropped from 57.8% to 48.8%.

6.8. S UPPLEMENTARY S TUDY R ESULTS : P LAY- BY-P LAY DATA                                                131


  LLM Judge                   Error span          Error spans        Precision       Recall        F1
                               overlap             accepted
  D EEP S EEK -V4-P RO           Exact                 63               11.2          10.5        10.8
                                 Partial               366              55.1          60.9        57.8
  G PT-4 O                       Exact                  67              11.8          11.1        11.5
                                 Partial               292              42.0          48.6        45.0

     Table 6.9: Span-level agreement between each LLM judge and the human annotation in the
     30 play-by-play summaries, which contain 601 human error spans. D EEP S EEK -V4-P RO marked
     570 error spans and G PT-4 O marked 567. Error spans accepted counts the human error spans
     with an exact overlap or an accepted partial overlap (Figure 6.8); the partial rows also count the
     exact overlaps. Precision, recall, and F1 are in %.


G PT-4 O found 225, and its F1 dropped from 45.0% to 35.7%. The analysis for these lower scores
shows the following observations:

    • Both judges agreed most on NUMBER errors, which account for almost half of the human-
        annotated error spans, 292 of 601 (Table 6.10b). D EEP S EEK -V4-P RO reached an F1 of
        70.3%, and G PT-4 O scored 55.7%.

    • Both judges agreed far less on NAME errors, where D EEP S EEK -V4-P RO and G PT-4 O
        achieved 34.3% and 24.5%, respectively. The agreement was even lower for WORD-
        OBJECTIVE and WORD-SUBJECTIVE errors. The judges’ false positives followed the
        same pattern (Table B.3 in Section B.6): among the main categories, NUMBER spans were
        the most reliable for both judges, whereas most WORD spans matched no human-annotated
        error, up to 80.6% of G PT-4 O’s WORD-SUBJECTIVE spans.

    • The human annotation contains only 5 NOT-CHECKABLE errors and 1 OTHER error, which
        is insufficient for a meaningful comparison between the judges.

CONTEXT errors. The human annotation contains 15 CONTEXT errors. In each of them, the
summary presents a player as if he played for a team in the game when he did not. D EEP S EEK -
V4-P RO found 12 of these errors and G PT-4 O found 14, and both judges categorised all of them
as NAME. Under the original protocol, these cases would count as NAME errors (Section 6.3.3),
and the judges’ category is defensible. Human annotators applied the CONTEXT definition of this
thesis consistently, with an inter-annotator F1 of 80.0% (Table 6.7). Future studies that compare
LLM judges with human annotators could use the original CONTEXT definition instead. They
could also refine the CONTEXT definition with feedback from other researchers, which would
help resolve difficult cases so that human annotators and LLM judges can apply this category
consistently.
6.8.3    Input Structure
As the judge input was fixed (Section 6.7.3), differences in agreement across the three input
structures come from the summaries that L LAMA generated in the main study. Both judges agreed
most with the human annotation on the summaries generated from unstructured input and least on
those generated from JSON input. Table 6.11 shows the following observations:

6.8. S UPPLEMENTARY S TUDY R ESULTS : P LAY- BY-P LAY DATA                                              132

        LLM Judge                Error spans with same          Precision          Recall         F1
                                        category
        D EEP S EEK -V4-P RO               304                     47.2             50.6         48.8
        G PT-4 O                           225                     34.0             37.4         35.7

(a) Overall. Of the 366 accepted error spans for D EEP S EEK -V4-P RO and 292 for G PT-4 O
(Table 6.9), 304 and 225 also have the human error’s category.

                                                   D EEP S EEK -V4-P RO             G PT-4 O
            Category                 Human          P      R        F1        P        R        F1
            NUMBER                        292    63.5    78.8      70.3     52.4     59.6      55.7
            NAME                           80    30.1    40.0      34.3     22.1     27.5      24.5
            WORD-OBJECTIVE                172    30.3    19.2      23.5     16.9     15.7      16.3
            CONTEXT                        15       –     0.0       0.0        –      0.0       0.0
            WORD-SUBJECTIVE                36    16.7    19.4      17.9      6.5      5.6       6.0
            NOT-CHECKABLE                   5    16.7    40.0      23.5      0.0      0.0       0.0
            OTHER                           1       –     0.0       0.0        –      0.0       0.0

(b) Per category. Human gives the number of human error spans in each category; ‘–’ marks a
category that the judge never assigned.

     Table 6.10: Category-level agreement between each LLM judge and the human annotation
     in the 30 play-by-play summaries. A judge error span counts only when it is accepted at the span
     level (Figure 6.8) and has the same category as the human error span. P (precision), R (recall),
     and F1 are in %.


    • D EEP S EEK -V4-P RO reached an F1 of 66.0% on the unstructured summaries, 55.7% on the
        row summaries, and 45.1% on the JSON summaries. G PT-4 O followed the same order, with
        57.1% on unstructured, 36.3% on row, and 31.1% on JSON.

    • The unstructured summaries contain almost three times as many human-annotated errors
        as the JSON summaries, 331 against 117, but the judges marked only about one and a half
        times as many spans in them: D EEP S EEK -V4-P RO marked 232 spans in the unstructured
        summaries and 164 in the JSON summaries, and G PT-4 O marked 235 and 156, respectively.

    • Precision was lower on the JSON summaries: 38.4% for D EEP S EEK -V4-P RO and 25.0%
        for G PT-4 O, compared with 71.6% and 61.7% on the unstructured summaries. In the JSON
        summaries, more judge spans had no matching human-annotated error.

     The main study compared the input structures by errors per 100 words over 90 summaries,
30 games in three structures (Table 6.3). For comparison, this study computed the same error rate
for the human annotation and for each judge on the 30 summaries of the ten games, as shown in
Table 6.12. All three annotations rank the structures in the same order, with the fewest errors in
the JSON summaries and the most in the unstructured summaries, but the judges’ error rates vary
much less across structures than the human-annotated error rates.
6.8.4    Summary-Level Agreement
At the summary level, this study tests whether the judges identify which summaries contain more
errors. For each of the 30 play-by-play summaries, it computes the errors per 100 words once
from the human annotation and once from each judge, and compares them with Spearman’s rank

6.8. S UPPLEMENTARY S TUDY R ESULTS : P LAY- BY-P LAY DATA                                               133

     LLM Judge              Input structure Human Judge spans Accepted                P     R     F1
     D EEP S EEK -V4-P RO Row                    153          174          99       48.9 64.7 55.7
                          JSON                   117          164           64      38.4 54.7 45.1
                          Unstructured           331          232          203      71.6 61.3 66.0
     G PT-4 O               Row                  153          176          68       30.7 44.4 36.3
                            JSON                 117          156           48      25.0 41.0 31.1
                            Unstructured         331          235          176      61.7 53.2 57.1

     Table 6.11: Span-level agreement by input structure in the 30 play-by-play summaries (10 per
     structure). Human is the number of human error spans, Judge spans is the number of error spans
     the judge marked, and Accepted is the number of human error spans with an accepted overlap, as
     in Figure 6.8. Recall (R) is the proportion of human error spans that the judge found. Precision
     (P) is the proportion of judge spans that overlap at least one accepted human error span. Because
     one judge span can cover several human error spans, precision cannot be read directly from the
     Accepted column. P, R, and F1 are in %.

                  Input structure      Human       D EEP S EEK -V4-P RO        G PT-4 O
                  Row                    3.88                4.41                4.46
                  JSON                   2.89                4.05                3.85
                  Unstructured           8.28                5.80                5.88

     Table 6.12: Errors per 100 words by input structure. The human annotator and each LLM
     judge marked errors in the 30 play-by-play summaries (10 games). The counts include all seven
     error categories. The error rate is calculated by dividing the number of errors by the number of
     words and multiplying by 100, pooled over the ten summaries of each structure.


correlation ρ. A value of 1 means both rank the summaries in the same order, 0 means no correlation,
and −1 means the opposite order. The correlation was 0.71 for D EEP S EEK -V4-P RO and 0.65 for
G PT-4 O (p < 0.05 for both; Table 6.13), so both judges ranked the summaries in a similar order to
the human annotation.
     This test has two limitations: (i) the correlation compares only the number of errors per
summary and does not check whether the judge marked the same errors as the human annotator,
so it also counts the judges’ false positives; and (ii) it pools the summaries of all three structures,
so it partly reflects the higher error rates of the unstructured summaries, which both the human
annotation and the judges show (Section 6.8.3).
6.8.5   Qualitative Analysis
In the human annotation protocol (Thomson et al., 2023; Sundararajan et al., 2025), annotators
could add a correction for each error, but this was optional. This study asked each judge to give both
a correction and an explanation for every error. The correction shows what the judge considered
correct, whereas the explanation shows how the judge arrived at that decision. The examples below
show where this reasoning succeeded and where it failed.
Successful cases. The judges found some NUMBER and NAME errors and gave the same correction
as the human annotator. In example a, D EEP S EEK -V4-P RO counted Trae Young’s points in the
fourth quarter. In example b, it replaced the wrong bench player with the correct one. For readability,
only example b of the two successful cases shows the judge’s explanation.

6.8. S UPPLEMENTARY S TUDY R ESULTS : P LAY- BY-P LAY DATA                                     134

                    LLM Judge              Spearman ρ       p      Summaries
                    D EEP S EEK -V4-P RO       0.71       < 0.05       30
                    G PT-4 O                   0.65       < 0.05       30

    Table 6.13: Rank correlation between human and LLM judge errors per 100 words over the
    30 play-by-play summaries of all three input structures.


 a. The judge counted the points in the quarter and gave the same correction.
 Sentence: In the fourth quarter, the Hawks started strong, with Young scoring 5U points.
 Human: 5U → 2
 Judge LLM (D EEP S EEK -V4-P RO): Young scoring 5 pointsU → Young scoring 2 points

 b. The judge replaced the wrong player with the correct one.
 Sentence: However, the Pelicans’ bench, led by Jordan Hawkins and Jose AlvaradoN , helped
 to maintain the Pelicans’ advantage.
 Human: Jose AlvaradoN → Brandon Boston Jr.
 Judge LLM (D EEP S EEK -V4-P RO): Jordan Hawkins and Jose AlvaradoN → Jordan Hawkins
 and Brandon Boston Jr.
 Explanation: In Q2, the Pelicans’ bench scoring was led by Jordan Hawkins and Brandon
 Boston Jr., not Jose Alvarado.

Failure cases. The span and category scores do not show every failure in the judges’ reasoning.
The four examples below show cases in which a judge located a human-annotated error but
reasoned about it incorrectly. In examples c and d, G PT-4 O misread the game data. In example e,
D EEP S EEK -V4-P RO corrected the wrong play. In example f, the correction contradicts the judge’s
own explanation.

 c. The judge used the game total instead of one stretch of play.
 Sentence: The Hornets’ Mark Williams made a significant impact, scoring 9U points, including
 two dunks, to keep his team in the game.
 Human: 9U → 8; Judge LLM (GPT-4o): 9 pointsU → 31 points
 Explanation: Mark Williams scored 31 points in the game, not 9.

 d. The judge labelled a checkable run as NOT-CHECKABLE.
 Sentence: However, the Celtics responded with a 10-2 runWo , capped off by a 3-pt jump shot
 from Pritchard.
 Human: runWo → stretch
 Judge LLM (GPT-4o): 10-2 run (NOT-CHECKABLE), no correction
 Explanation: The data does not provide specific run details to confirm or deny a 10-2 run by the
 Celtics in Q4.

6.9. S UPPLEMENTARY S TUDY R ESULTS : B OX -S CORE DATA                                                135

                           Judge
  LLM Judge                         Human      Missed    Found     Found, by non-overlapping words
                           input
                                                                   Exact    ≤2            >2
  D EEP S EEK -V4-P RO     Row         31        17        14        2       5             7
                           JSON        31        12        19        3       7             9
  G PT-4 O                 Row         31        19        12        4       5             3
                           JSON        31        13        18        3      10             5
  Total                               124        61        63        12     27             24

      Table 6.14: Human error spans that each judge found or missed in the 10 box-score
      summaries, following the procedure in Figure 6.8. Human is the number of human error spans.
      Found counts the human error spans that a judge span partially overlaps, and Missed counts the
      rest. This study reviewed all 24 error spans with more than two non-overlapping words and
      accepted all of them.


 e. The judge replaced the play with the next one in the sentence.
 Sentence: In the fourth quarter, the Hornets made a dramatic comeback, with LaMelo Ball
 making a 2-point layupWo and Mark Williams making a 2-point dunk.
 Human: layupWo → jump shot
 Judge LLM (D EEP S EEK -V4-P RO): LaMelo Ball making a 2-point layupN → Mark Williams
 making a 2-point dunk
 Explanation: The play-by-play shows Mark Williams made a 2-pt dunk at 10:08 in Q4, not
 LaMelo Ball with a layup.

 f. The correction contradicts the explanation.
 Sentence: However, the Nuggets quickly responded, with Christian Braun and Michael Porter
 Jr. combining for 10U points to put Denver up 14-10.
 Human: 10U → 12
 Judge LLM (D EEP S EEK -V4-P RO): combining for 10 pointsU → combining for 10 points
 Explanation: Christian Braun scored 4 points and Michael Porter Jr. scored 5 points before
 Denver led 14-10. That is 9 points, not 10.


6.9       Supplementary Study Results: Box-Score Data
This section reports the agreement between each LLM judge and the human annotation on the 10
box-score summaries. Each judge received the box score as row or as JSON input.
6.9.1     Error Span Overlap
This study matched the judge spans with the human-annotated error spans in the same way as for
the play-by-play summaries (Figure 6.8). Table 6.14 shows the human-annotated error spans that
each judge found or missed. All 24 partial overlaps that needed review were accepted, with none
rejected.
      Table 6.15a shows the span-level results. Both judges achieved a higher F1 with JSON input
than with row input. D EEP S EEK -V4-P RO reached 66.2% with JSON, whereas it obtained 49.3%
with row. G PT-4 O scored 44.0% with JSON and 25.0% with row. With row input, G PT-4 O marked
65 error spans, whereas D EEP S EEK -V4-P RO marked 24. Most of the G PT-4 O spans matched no

6.9. S UPPLEMENTARY S TUDY R ESULTS : B OX -S CORE DATA                                              136

     LLM Judge                Judge      Error spans found      Precision     Recall        F1
                              input
     D EEP S EEK -V4-P RO      Row               14               54.2          45.2       49.3
                              JSON               19               72.0          61.3       66.2
     G PT-4 O                  Row               12               18.5          38.7       25.0
                              JSON               18               35.4          58.1       44.0

(a) Span level. Error spans found counts the human error spans that a judge span partially overlaps.

     LLM Judge                Judge      Error spans with       Precision     Recall        F1
                              input       same category
     D EEP S EEK -V4-P RO      Row               11               45.8          35.5       40.0
                              JSON               15               60.0          48.4       53.6
     G PT-4 O                  Row               6                 9.2          19.4       12.5
                              JSON               13               27.1          41.9       32.9

(b) Category level. Error spans with same category counts the human error spans that a judge span
partially overlaps, where the judge assigns the same category.

     Table 6.15: Agreement between each LLM judge and the human annotation on the 10
     box-score summaries, which contain 31 human error spans. Each judge received the box score as
     row or as JSON input. DeepSeek-V4-Pro marked 24 error spans with row input and 25 with
     JSON input, whereas G PT-4 O marked 65 and 48. Precision, recall, and F1 are in %.


human-annotated error, and its precision dropped to 18.5%. As the box-score summaries contain
only 31 human-annotated errors, one matched error changes recall by 3.2 points. For this reason, a
larger set of box-score summaries is needed to confirm these differences.
6.9.2   Error Categories
Table 6.15b shows the category-level results, where both judges achieved a higher F1 with JSON in-
put than with row input. D EEP S EEK -V4-P RO outperformed G PT-4 O with both inputs. D EEP S EEK -
V4-P RO reached 53.6 with JSON and 40.0 with row, whereas G PT-4 O scored 32.9 with JSON and
only 12.5 with row.
     Table 6.16 presents the results for each error category. For NUMBER, D EEP S EEK -V4-P RO
with JSON input found all 11 human-annotated errors and reached an F1 of 84.6. For WORD-
OBJECTIVE, D EEP S EEK -V4-P RO found 3 of the 12 human-annotated errors with either input,
whereas G PT-4 O found 2 with row and 3 with JSON. D EEP S EEK -V4-P RO found none of the 7
WORD-SUBJECTIVE errors, whereas G PT-4 O found 1 with row input. The box-score summaries
contain no CONTEXT errors, but G PT-4 O labelled one span as CONTEXT with row input and one
with JSON input.
Examples. Among the 39 error spans accepted without review, 12 had an exact overlap. In 20 of
the remaining 27 errors, the human annotator marked a number, whereas the judge marked the
number with its statistic, as in example a. In example b, both judges with JSON input marked
the same player name (NAME) as the human annotator but corrected it to a different player. In
example c, G PT-4 O marked the same phrase but categorised it as WORD-SUBJECTIVE, whereas
the human annotator categorised it as WORD-OBJECTIVE. Examples a and b count at both the
span and category levels, whereas example c counts at the span level only.

6.9. S UPPLEMENTARY S TUDY R ESULTS : B OX -S CORE DATA                                               137

                                                  DeepSeek-V4-Pro              G PT-4 O
             Category                  Human         P      R     F1      P        R       F1
             NUMBER                         11    53.3    72.7   61.5    6.7    27.3      10.7
             NAME                            1       –     0.0    0.0    0.0     0.0       0.0
             WORD (OBJECTIVE)               12    60.0    25.0   35.3   20.0    16.7      18.2
             CONTEXT                         0       –       –      –    0.0       –         –
             WORD (SUBJECTIVE)               7     0.0     0.0    0.0   16.7    14.3      15.4
             NOT CHECKABLE                   0     0.0       –      –    0.0       –         –

                           (a) Row input to LLM Judge (Box-score).

                                                  DeepSeek-V4-Pro              G PT-4 O
            Category                  Human        P        R     F1      P         R       F1
            NUMBER                         11    73.3    100.0   84.6   28.1     81.8      41.9
            NAME                            1    50.0    100.0   66.7   50.0    100.0      66.7
            WORD (OBJECTIVE)               12    60.0     25.0   35.3   37.5     25.0      30.0
            CONTEXT                         0       –        –      –    0.0        –         –
            WORD (SUBJECTIVE)               7     0.0      0.0    0.0    0.0      0.0       0.0
            NOT CHECKABLE                   0       –        –      –      –        –         –

                          (b) JSON input to LLM Judge (Box-score).

    Table 6.16: Agreement for each error category in the 10 box-score summaries, with the box
    score given to the judge as row or JSON input. A judge span counts when it partially overlaps a
    human error span with the same category. Human is the number of human error spans. P, R, and
    F1 are in %. A precision of 0.0 with no human errors means the judge used the category but the
    human annotation did not. ‘–’ means neither the judge nor the human used the category.


 a. Partial overlap, same category, and same correction.
 Sentence: The Nuggets’ impressive performance was led by Nikola Jokić, who recorded a
 remarkable 36 points, 15U rebounds, and 11 assists, achieving a triple-double.
 Human: 15U → 22
 Judge LLM (D EEP S EEK -V4-P RO, both inputs; G PT-4 O, JSON input): 15 reboundsU → 22
 rebounds

 b. Exact overlap and same category, but a different correction.
 Sentence: The Raptors’ bench players, including Bruce Brown and Ochai AgbajiN , also made
 notable contributions to the team’s victory.
 Human: Ochai AgbajiN → Jamal Shead
 Judge LLM (D EEP S EEK -V4-P RO and G PT-4 O, JSON input): Ochai AgbajiN → Chris Boucher

 c. Exact overlap, but a different category.
 Sentence: They made 43 field goals and 12 three-pointers, but struggled from the free throw
 lineWo , converting just 13 of 15 attempts.
 Human: struggled from the free throw lineWo → they did not struggle; they made 13 of 15
 free throws
 Judge LLM (GPT-4o, both inputs): struggled from the free throw line (WORD-SUBJECTIVE),
 no correction

6.10. D ISCUSSION                                                                               138

6.10     Discussion
This section discusses what the results show about LLM judges as automatic evaluators of factual
accuracy.
Same ranking, but smaller differences. Both judges marked the fewest errors in summaries
generated from JSON input, followed by row and unstructured input, as in the human annotation,
but the differences between the input structures were smaller (Table 6.12). In the human annotation,
the error rate of the unstructured summaries was almost three times that of the JSON summaries,
whereas for both judges it was only about one and a half times. When compared with the human
annotation, the judges marked more errors in the JSON and row summaries and fewer in the unstruc-
tured summaries. Their precision was lowest on the JSON summaries, which contain the fewest
human-annotated errors (Table 6.11). Between 62% and 81% of their WORD-OBJECTIVE and
WORD-SUBJECTIVE spans were false positives, matching no human-annotated errors (Table B.3).
Among the spans checked manually, the judges marked some correct claims as errors, such as a
correct lead or shot type that the game data support; such spans weigh most in summaries with few
errors. A study that compared input structures using only LLM judges would have found the same
ranking, but it may have understated how much the input structure affects factual accuracy.
Input structure also affects the judge. For the same box-score summaries, both judges agreed
more with the human annotation when they received the box score as JSON, and most of this gain
was in NUMBER errors. The JSON input was about three times as long as the row input, and the
longer input did not reduce agreement. This result suggests that input structure affects evaluation
as well as generation, although the box-score subset is small.
Finding an error versus categorising it. The judges agreed more with the human annotation on
the error span than on the category. They usually marked a wider span than the human annotator,
such as a number together with its statistic. For the category, they agreed most on NUMBER errors
and much less on WORD-OBJECTIVE and WORD-SUBJECTIVE errors. They labelled every
CONTEXT error as NAME, which matches the original definition of CONTEXT rather than the
definition in this thesis (Section 6.3.3). Previous work found similar patterns: LLMs mark longer
spans than human annotators in data-to-text outputs (Kasner et al., 2026), and they find errors more
reliably than they categorise them (Song et al., 2024).
Detecting an error versus reasoning about it. A matched span does not always mean that the
judge understood the error. The corrections and explanations that this study collected showed cases
in which a judge detected an error that the human annotator marked but reasoned about it incorrectly
(Section 6.8.5). G PT-4 O misread the game data (for example by using a player’s game total instead
of his points in one stretch of play, or by labelling a scoring run as NOT-CHECKABLE), and
D EEP S EEK -V4-P RO corrected a different play from the one the summary described. In several
other cases, a judge’s correction contradicted its own explanation, as in the example shown in
Section 6.8.5. This study accepted exact overlaps and overlaps with at most two extra words without
reviewing the correction, so such cases count as agreement in the span scores, and also in the
category scores when the judge chose the same category as the human annotation. As a result, the
agreement scores may make the judges appear to understand more errors than they did. Future
work could analyse the judges’ reasoning in more depth, for example by asking them to reason step
by step, enabling the thinking mode of models such as D EEP S EEK -V4-P RO, or reviewing every

6.11. C ONCLUSION                                                                              139

correction against the game data.
Limitations. The play-by-play summaries cover 10 games in one domain, with three input structures
(30 summaries) and one generation model (L LAMA -3.1-70B). One annotator marked all errors,
and a second annotator marked 5% of the play-by-play summaries in the main study to measure
agreement (Table 6.7). This study compared the judges with the first annotator’s annotation only,
and no inter-annotator agreement is reported for the box-score summaries. Each judge ran once on
each summary at temperature 0. LLM outputs can still vary between runs at this setting, and other
LLM judges may give different results. The prompt was refined during development, including the
role, the category descriptions and the annotation rules, but this study did not compare different
versions of the prompt, so the results may be sensitive to its wording. The judges received the
play-by-play data as row input only, and this study did not test JSON input on the play-by-play
summaries. The games took place before the release of D EEP S EEK -V4-P RO, and its training
data may include reports of these games. The box-score comparison draws on a small set of 31
human-annotated errors. To confirm these findings, including human-annotated summaries from
more games would provide stronger evidence.

6.11     Conclusion
This chapter studied how the structure of complex input data affects the factual accuracy of sum-
maries generated from NBA play-by-play data. In the main study, human error annotation showed
that summaries generated from structured input contained fewer factual errors than summaries gen-
erated from unstructured input. In the supplementary study, two LLM judges, D EEP S EEK -V4-P RO
and G PT-4 O, followed the same error annotation protocol as the human annotators. Their results
answer RQ4 (Section 6.1.1) as follows:
     RQ4.1. Both judges found many of the human-annotated error spans in the play-by-play
summaries, 60.9% for D EEP S EEK -V4-P RO and 48.6% for G PT-4 O. They usually marked a wider
span than the human annotator, so few spans matched exactly.
     RQ4.2. The judges’ agreement with the human annotation dropped when the category also
had to match. Both judges agreed most on NUMBER errors and much less on WORD-OBJECTIVE
and WORD-SUBJECTIVE errors, and they labelled every CONTEXT error as NAME, consistent
with the definition of CONTEXT in the original protocol.
     RQ4.3. Both judges ranked the three input structures in the same order as the human annotation,
from the fewest to the most errors (JSON, row, unstructured), but with smaller differences between
them.
     RQ4.4. The judges did not consistently agree more with the human annotation on box-score
summaries (generated from aggregated game statistics) than on play-by-play summaries (generated
from detailed event-level data): D EEP S EEK -V4-P RO with JSON input agreed more (span F1 of
66.2% against 57.8%), G PT-4 O with JSON input agreed about as much, and both judges agreed
less with row input. The box-score subset is small (10 summaries with 31 human-annotated
errors, the same for both judge inputs), so a few matched or missed errors can change these scores
considerably.
     RQ4.5. Both judges agreed more with the human annotation when they received the box score
as JSON rather than as row input, mainly on NUMBER errors.

6.11. C ONCLUSION                                                                             140

     The judges’ corrections and explanations also showed reasoning errors, such as misreading the
game data, so a matched span did not always mean that the judge understood the error. LLM judges
can support human error annotation, particularly for NUMBER errors and, to a lesser extent, for
NAME errors. Human annotators need to remain in the loop to check the judges’ spans, categories,
and reasoning, and these checks also show where LLM judges need to improve before they can be
trusted for automatic error annotation.

Chapter 7


Conclusion

This thesis addressed the “garbage in, garbage out” problem in neural data-to-text generation in
two domains: the Politics subset of the ToTTo dataset and NBA basketball game data. It focused on
factual errors, a type of hallucination in which the output states something that the input does not
support, and asked whether these errors can be traced back to problems in the input. To answer this,
the thesis examined how to reliably evaluate factual errors in the output text (RQ1), how the quality
and structure of the input affect these errors (RQ2 and RQ3), and whether LLM judges agree with
human annotation (RQ4).

7.1      Answers to the Research Questions
The studies in Chapters 4 to 6 answered the research questions (Section 1.2) as follows:

      • RQ1: The error annotation protocol, adapted from Thomson et al. (2023), provided a fine-
        grained approach to evaluating errors in generated text. All three studies shared its core
        categories and adapted the remaining categories to each domain (Table 3.1), and the human
        annotators reached high agreement in each study (Tables 4.4, 5.7 and 6.7). The marked error
        spans and categories provided deeper insight than a single score from an automatic metric:
        they showed which parts of the output were wrong, the type of each error, and its correction,
        which together revealed input problems behind many errors (Section 5.2).

           – The adapted protocol proved most reliable for NUMBER and NAME errors, moder-
             ately reliable for WORD, CONTEXT, and ADDITION errors, where their boundaries
             overlapped (Table 5.7), and least reliable for WORD-SUBJECTIVE errors in the NBA
             study, which depend on the annotator’s judgement (Table 6.7).
           – NOT-CHECKABLE and OTHER errors were too few to assess agreement reliably.
           – The definition of CONTEXT was revised in each study based on discussions with the
             human annotators, but the LLM judges did not identify any CONTEXT errors. Future
             work could refine it with more annotators and clearer examples, and test it in other
             domains and tasks.

      • RQ2: Input-quality interventions that converted a non-standard input into a standard tabular
        form, by splitting non-atomic cells into atomic cells, completing missing details, expanding
        uninformative values, and flattening nested headers, together reduced factual errors sub-
        stantially without retraining the models. On all error samples from the pilot study, these

7.2. I MPLICATIONS OF THE F INDINGS                                                                 142

        interventions reduced the error count by 62% and 57% for the two T5 models (Table 5.4),
        and on 40 selected challenging samples by 46% to 76% across four models (Table 5.5). The
        interventions did not resolve errors caused by the order of entity names or by sentence-form
        content, as these problems concern the structure of the input rather than its quality, which led
        to the study of input structure in RQ3.

      • RQ3: The human error annotation of 180 summaries showed that the input structure had a
        significant impact on both the factual error rates and the error types in complex data-to-text
        summaries, generated from NBA play-by-play logs of over 450 plays per game. When
        compared with unstructured input, JSON input reduced the error rate (errors per 100 words)
        by 68% for L LAMA and 62% for Q WEN, and row-structured input by 53% for L LAMA
        and 51% for Q WEN (Table 6.4), although JSON was by far the longest input. The input
        structure also changed the error types: it affected all five main error categories (NUMBER,
        NAME, WORD-OBJECTIVE, WORD-SUBJECTIVE, and CONTEXT), and CONTEXT
        errors occurred only with unstructured input. The two models differed only with unstructured
        input, so the choice of input structure had a larger effect on factual errors than the choice
        between the two models.

      • RQ4: On complex data-to-text summaries, LLM judges that followed the same error anno-
        tation protocol as the human annotators agreed with the human annotation to a moderate
        extent on error spans and less on error categories (Chapter 6). On 30 play-by-play summaries,
        the span-level F1 score was 57.8% for D EEP S EEK -V4-P RO and 45.0% for G PT-4 O, and it
        dropped to 48.8% for D EEP S EEK -V4-P RO and 35.7% for G PT-4 O when the error category
        also had to match (Table 6.10). Agreement also varied across the input structure: it was
        highest on summaries generated from unstructured input and lowest on those generated from
       JSON input, and the judges agreed more when they received the box score input as JSON
        rather than as row; this suggests that input structure matters for evaluation as well as for
        generation. Both judges agreed most on NUMBER errors, and their explanations showed
        reasoning errors, such as misreading the game data, so they can support human annotation
        but not yet replace it.

      Together, these answers show that the input was an important source of factual errors, which
can be addressed without retraining the models. The models made fewer errors when each fact
appeared as an atomic value with an informative header, as in the transformed ToTTo inputs and the
row and JSON structures of the NBA play-by-play logs, and the fewest errors with JSON. Although
the input transformations and the structured input reduced the errors, they did not eliminate them,
so they represent a first step towards factual accuracy rather than a complete solution.

7.2      Implications of the Findings
The findings of this thesis have implications for the evaluation of factual errors in the output text,
for the quality and structure of the input, and for the use of LLM judges.
Fine-Grained Error Annotation. Error annotation at the span and category level (RQ1) made it
possible to trace factual errors back to problems in the input, so evaluation of data-to-text systems
can diagnose where errors come from, not only count them. The protocol has also been adapted to

7.3. L IMITATIONS                                                                                    143

NHL ice hockey summaries in a BSc dissertation (O’Hare, 2025), discussed in Section 6.5.3, which
suggests that other domains can adopt it. The cost of such annotation grows with the complexity of
the input, as a single NBA play-by-play summary took 30 to 60 minutes to annotate, sometimes up
to 90 minutes.
Input Quality as a Source of Factual Errors. Some factual errors, which might otherwise be
attributed to the model, may originate in the input. Dušek et al. (2019) showed this for the E2E
dataset, where cleaning semantic noise from the training data reduced errors. Chapter 5 extended it
to the more heterogeneous tables in ToTTo by transforming the input at generation time without
retraining (RQ2). Some of the input problems behind these errors, such as non-atomic values,
missing details, and uninformative headers, are not specific to the ToTTo dataset and other tabular
datasets built from existing sources may have them too. In accuracy-critical domains such as
clinical summaries, financial reports, and weather forecasts, these results suggest that the input
should be examined for such problems and transformed before the model’s parameters are changed.
Input Structure as a Design Choice. As the choice of input structure affected factual errors more
than the choice between the two LLMs (RQ3), studies that compare LLMs on data-to-text tasks
could report the input structure they use and test more than one where possible.
Assessing LLM Judges. An LLM judge (RQ4) that marks error spans overlapping with those of
human annotators may still assign the wrong category or misunderstand the error. Studies that use
LLM judges could check their categories and reasoning as well as their spans, and use the judges to
support human annotators rather than to replace them.

7.3     Limitations
This section sets out the limitations of the studies in Chapters 4 to 6.
Domains. The thesis studies two domains in English: the Politics subset of ToTTo, a released
benchmark dataset, and NBA basketball, whose play-by-play and box-score data are publicly
available. Domains with noisier input, such as the physiological time series in BabyTalk (Portet
et al., 2009), which is not publicly available, or more interpretive output, such as clinical or financial
summaries, may produce different kinds of errors, and the thesis does not test whether its findings
transfer to those domains.
Evaluation Scope. The evaluation measures faithfulness to the input only. Omissions are counted
in Chapters 4 and 5, but not analysed further, and fluency, coherence, and the usefulness of the
summaries to readers are not assessed. On the 40 selected challenging ToTTo samples, the input
transformation reduced factual errors but increased omissions (Chapter 5), so its effect on the
completeness of the output remains unclear.
Annotation. The author annotated all outputs in the three studies, and additional annotators
annotated a subset of the outputs in each study to measure agreement (Sections 4.5, 5.4.2 and 6.4.5).
The size of this subset reflects the cost of the task, which increased from short ToTTo outputs to
play-by-play summaries that took over 30 minutes each to annotate. In Chapter 5, the author both
transformed the inputs and annotated the outputs generated from them, so the comparison was not
blind. The additional annotators had not transformed the inputs, which reduces the risk of bias
but does not eliminate it. The definition of CONTEXT was revised in each study (Section 3.3.3),

7.4. F UTURE W ORK                                                                                  144

so CONTEXT counts are not directly comparable across chapters or with the original protocol
(Thomson et al., 2023).
Generation Models. The studies used open models released between 2020 and 2024: fine-tuned
T5 models and prompted L LAMA 2 models on ToTTo, and L LAMA-3.1-70B and Q WEN-2.5-72B
on the NBA data. The T5 and L LAMA 2 models are much less capable than the leading models in
2026, so the ToTTo results may differ for current models. The NBA study used only two models of
similar size, so the effect of input structure may differ for smaller or larger models.
Prompting. The NBA study used one zero-shot prompt for all three input structures, which differed
only in the description of the input format, and the LLM judges used one annotation prompt that
was refined during development. Neither the main nor the supplementary study tested few-shot
prompting or compared other wordings of the prompt, although prompt design can affect factual
errors (Section 6.5.3), so the results may be sensitive to the prompt.
LLM Judges. The supplementary study evaluated two LLM judges on summaries from one model.
D EEP S EEK -V4-P RO was used with its thinking mode turned off for a fair comparison with G PT-
4 O, so the results may differ with reasoning enabled. The games took place before the release of
D EEP S EEK -V4-P RO, so its training data may include reports of these games.

7.4      Future Work
The findings and limitations of this thesis suggest several directions for future work.
Multi-Agent Pipeline
The input transformations in Chapter 5 were made manually, as the ToTTo Politics validation
inputs contain 892 distinct column headers, which makes a single rule-based transformation script
impractical. A prompted LLM can interpret column headers it has not seen before, so a multi-agent
pipeline could automate the transformation for ToTTo and for other tabular or event-log inputs, and
extend it to generation and evaluation:

      • Input Normalisation Agent: identifies the input problems present and selects the fix:
        deterministic rules where they exist, such as splitting non-atomic cells on their delimiters,
        retrieving missing cells from the source table, and expanding symbols or abbreviations from
        a lookup table, as the transformations in Chapter 5 did for symbols in ToTTo tables and
        the preprocessing in Chapter 6 did for player initials; a prompted LLM only where no rule
        applies, for example to interpret an unseen header, with its changes flagged for review.

      • Content Selection and Generation Agent: carries out the stages of the rule-based pipeline
       (Section 2.1.2), from data interpretation to content selection and realisation, with each stage’s
        output verified against the normalised input before the next stage. Scores and scoring runs
        come from a calculation tool, so that the model does not perform the arithmetic itself, and
        the summary is written one quarter at a time, with a final verification of the full text.

      • Evaluation Agent: annotates the final summary with the error annotation protocol, using
        the same tools to verify each claim. NUMBER and NAME errors can be verified against
        the data, whereas WORD and CONTEXT errors would still go to a human annotator, who
        accepts or rejects each annotation in a review interface such as the one used in Figure B.5.

7.4. F UTURE W ORK                                                                               145

Input Structure
Chapter 6 compared three input structures on NBA play-by-play data. A comparison across further
formats, such as Markdown and XML, and across other domains with long event-level input, such as
NHL ice hockey logs (O’Hare, 2025), would show whether the observed ranking of input structures
generalises.
Prompt Sensitivity
The NBA study used a single zero-shot prompt for all three input structures (Section 7.3). On
NHL play-by-play data, O’Hare (2025) adapted the error annotation protocol and found that the
choice of prompt changed both the number and the type of factual errors. Several prompt variants
could be tested to measure whether specific error categories respond to prompt changes, as L LAMA
computed player totals despite an instruction not to (Section 6.5.3). The human-annotated errors
from Chapter 6 could serve as few-shot examples of errors to avoid, or as training data for prompt
tuning, with a held-out set of annotated summaries used to measure the reduction in errors.
Completeness and Error Severity
Omissions were recorded in the ToTTo studies but not annotated as errors, and they increased after
the input transformation in Chapter 5. A future study could annotate omissions in addition to factual
errors, to test whether transforming the input also leads the model to leave out important content.
The protocol also counts every error equally, although some errors matter more than others: stating
the wrong winner of a game is more serious than describing a jump shot as a layup. In medical or
financial summaries, an omission can be as serious as a factual error, for example when a summary
leaves out an abnormal test result or a financial loss. A severity scale for errors and omissions
would show whether changes to the input reduce the most serious problems. Such annotation may
still need human annotators, as Osuji et al. (2026) found that an LLM judge assessed omissions
less reliably than additions for long inputs.
Other Genres and Input Data
Future work could repeat the input intervention studies of Chapters 5 and 6 with EuroLeague games.
The EuroLeague provides play-by-play data and box scores for each game, and using it may require
permission or access through a public API, if available. Other sports with play-by-play data, such
as ice hockey, baseball, and football, could test whether the findings on input structure hold beyond
basketball, in collaboration with researchers who have domain knowledge in these sports. Other
genres, such as financial reports and weather forecasts, would need support from domain experts.
These genres would show whether input interventions also reduce factual errors and how the errors
differ. They may also need new error categories to be defined.

Bibliography

Alibaba Cloud (2025). Alibaba cloud ai platform. https://www.alibabacloud.com/.
Angeli, G., Liang, P., and Klein, D. (2010). A Simple Domain-Independent Probabilistic Approach
  to Generation. In Li, H. and Màrquez, L., editors, Proceedings of the 2010 Conference on Empir-
  ical Methods in Natural Language Processing, pages 502–512, Cambridge, MA. Association for
  Computational Linguistics.
Anthropic (2024). The claude 3 model family: Opus, sonnet, haiku. Model card.
Bahdanau, D., Cho, K., and Bengio, Y. (2014). Neural machine translation by jointly learning to
  align and translate. arXiv preprint arXiv:1409.0473.
Balloccu, S., Schmidtová, P., Lango, M., and Dusek, O. (2024). Leak, cheat, repeat: Data
  contamination and evaluation malpractices in closed-source LLMs. In Graham, Y. and Purver,
  M., editors, Proceedings of the 18th Conference of the European Chapter of the Association
  for Computational Linguistics (Volume 1: Long Papers), pages 67–93, St. Julian’s, Malta.
  Association for Computational Linguistics.
Banerjee, S. and Lavie, A. (2005). METEOR: An automatic metric for MT evaluation with
  improved correlation with human judgments. In Proceedings of the ACL Workshop on Intrinsic
  and Extrinsic Evaluation Measures for Machine Translation and/or Summarization, pages 65–72,
  Ann Arbor, Michigan. Association for Computational Linguistics.
Belz, A. (2007). Probabilistic generation of weather forecast texts. In Sidner, C., Schultz, T., Stone,
  M., and Zhai, C., editors, Human Language Technologies 2007: The Conference of the North
  American Chapter of the Association for Computational Linguistics; Proceedings of the Main
  Conference, pages 164–171, Rochester, New York. Association for Computational Linguistics.
Belz, A. and Kow, E. (2009). System building cost vs. output quality in data-to-text generation.
  In Krahmer, E. and Theune, M., editors, Proceedings of the 12th European Workshop on
  Natural Language Generation (ENLG 2009), pages 16–24, Athens, Greece. Association for
  Computational Linguistics.
Belz, A., Mille, S., and Howcroft, D. M. (2020). Disentangling the properties of human evaluation
  methods: A classification system to support comparability, meta-evaluation and reproducibility
  testing. In Proceedings of the 13th International Conference on Natural Language Generation,
  pages 183–194, Dublin, Ireland. Association for Computational Linguistics.
Belz, A., Mille, S., and Thomson, C. (2025). Standard quality criteria derived from current NLP
  evaluations for guiding evaluation design and grounding comparability and AI compliance
  assessments. In Che, W., Nabende, J., Shutova, E., and Pilehvar, M. T., editors, Findings of the
  Association for Computational Linguistics: ACL 2025, pages 26685–26715, Vienna, Austria.
  Association for Computational Linguistics.

BIBLIOGRAPHY                                                                                  147

Belz, A. and Thomson, C. (2025). HEDS 3.0: The human evaluation data sheet version 3.0. In
  Arviv, O., Clinciu, M., Dhole, K., Dror, R., Gehrmann, S., Habba, E., Itzhak, I., Mille, S.,
  Perlitz, Y., Santus, E., Sedoc, J., Shmueli Scheuer, M., Stanovsky, G., and Tafjord, O., editors,
  Proceedings of the Fourth Workshop on Generation, Evaluation and Metrics (GEM²), pages
  60–81, Vienna, Austria and virtual meeting. Association for Computational Linguistics.
Belz, A., Thomson, C., and González Corbelle, J. (2026). The Shared Task on Reproducibility
  of Evaluations in NLP (ReproNLP) 2026: Overview and Results. In Mille, S., Gehrmann,
  S., Schmidtová, P., Dušek, O., Fadaee, M., Lo, K., Santus, E., and Stanovsky, G., editors,
  Proceedings of the Fifth Workshop on Generation, Evaluation and Metrics (GEM), pages 1055–
  1070, San Diego, California, USA. Association for Computational Linguistics.
Belz, A., Thomson, C., Reiter, E., Abercrombie, G., Alonso-Moral, J. M., Arvan, M., Braggaar, A.,
  Cieliebak, M., Clark, E., van Deemter, K., Dinkar, T., Dušek, O., Eger, S., Fang, Q., Gao, M.,
  Gatt, A., Gkatzia, D., González-Corbelle, J., Hovy, D., Hürlimann, M., Ito, T., Kelleher, J. D.,
  Klubicka, F., Krahmer, E., Lai, H., van der Lee, C., Li, Y., Mahamood, S., Mieskes, M., van
  Miltenburg, E., Mosteiro, P., Nissim, M., Parde, N., Plátek, O., Rieser, V., Ruan, J., Tetreault,
  J., Toral, A., Wan, X., Wanner, L., Watson, L., and Yang, D. (2023). Missing information,
  unresponsive authors, experimental flaws: The impossibility of assessing the reproducibility of
  previous human evaluations in NLP. In Tafreshi, S., Akula, A., Sedoc, J., Drozd, A., Rogers,
  A., and Rumshisky, A., editors, Proceedings of the Fourth Workshop on Insights from Negative
  Results in NLP, pages 1–10, Dubrovnik, Croatia. Association for Computational Linguistics.
Bengio, Y., Ducharme, R., Vincent, P., and Jauvin, C. (2003). A neural probabilistic language
  model. Journal of machine learning research, 3(Feb):1137–1155.
Bengio, Y., Simard, P., and Frasconi, P. (1994). Learning long-term dependencies with gradient
  descent is difficult. IEEE Transactions on Neural Networks, 5(2):157–166.
Bitincka, L., Ganapathi, A., Sorkin, S., and Zhang, S. (2010). Optimizing data analysis with
  a semi-structured time series database. In Proceedings of the 2010 Workshop on Managing
  Systems via Log Analysis and Machine Learning Techniques, SLAML’10, page 7, USA. USENIX
  Association.
Braun, D., Reiter, E., and Siddharthan, A. (2018). SaferDrive: An NLG-based behaviour change
  support system for drivers. Natural Language Engineering, 24(4):551–588.
Brill, E. and Moore, R. C. (2000). An improved error model for noisy channel spelling correction.
  In Proceedings of the 38th Annual Meeting of the Association for Computational Linguistics,
  pages 286–293, Hong Kong. Association for Computational Linguistics.
Brown, T., Mann, B., Ryder, N., Subbiah, M., Kaplan, J. D., Dhariwal, P., Neelakantan, A., Shyam,
  P., Sastry, G., Askell, A., et al. (2020). Language models are few-shot learners. Advances in
  neural information processing systems, 33:1877–1901.
Calò, E., Howcroft, D., Leppänen, L., Mahamood, S., Mille, S., Schmidtová, P., and {van Mil-
  tenburg}, E. (2026). Justify your prompts! Computational Linguistics, pages 1–12. In Special
  Collection: CogNet.
Castro Ferreira, T., Gardent, C., Ilinykh, N., van der Lee, C., Mille, S., Moussallem, D., and
  Shimorina, A. (2020). The 2020 bilingual, bi-directional WebNLG+ shared task: Overview and
  evaluation results (WebNLG+ 2020). In Castro Ferreira, T., Gardent, C., Ilinykh, N., van der Lee,

BIBLIOGRAPHY                                                                                     148

  C., Mille, S., Moussallem, D., and Shimorina, A., editors, Proceedings of the 3rd International
  Workshop on Natural Language Generation from the Semantic Web (WebNLG+), pages 55–76,
  Dublin, Ireland (Virtual). Association for Computational Linguistics.
Chen, M., Lu, X., Xu, T., Li, Y., Jingbo, Z., Dou, D., and Xiong, H. (2022). Towards table-to-text
  generation with pretrained language model: A table structure understanding and text deliberating
  approach. In Goldberg, Y., Kozareva, Z., and Zhang, Y., editors, Proceedings of the 2022
  Conference on Empirical Methods in Natural Language Processing, pages 8199–8210, Abu
  Dhabi, United Arab Emirates. Association for Computational Linguistics.
Cheng, Z., Dong, H., Wang, Z., Jia, R., Guo, J., Gao, Y., Han, S., Lou, J.-G., and Zhang, D. (2022).
  HiTab: A hierarchical table dataset for question answering and natural language generation. In
  Muresan, S., Nakov, P., and Villavicencio, A., editors, Proceedings of the 60th Annual Meeting
  of the Association for Computational Linguistics (Volume 1: Long Papers), pages 1094–1110,
  Dublin, Ireland. Association for Computational Linguistics.
Chirkova, N., Ajayi, T. O., Aycock, S., Mujahid, Z. M., Perlić, V., Borisova, E., and Vartampetian,
  M. (2026). LLM-as-a-qualitative-judge: automating error analysis in natural language generation.
  In Chen, P., Zouhar, V., Hu, H., Khanuja, S., Zhu, W., Haddow, B., Birch, A., Aji, A. F., Sennrich,
  R., and Hooker, S., editors, Proceedings of the First Workshop on Multilingual Multicultural
  Evaluation, pages 99–132, Rabat, Morocco. Association for Computational Linguistics.
Cho, K., van Merriënboer, B., Bahdanau, D., and Bengio, Y. (2014a). On the properties of neural
  machine translation: Encoder–decoder approaches. In Wu, D., Carpuat, M., Carreras, X., and
  Vecchi, E. M., editors, Proceedings of SSST-8, Eighth Workshop on Syntax, Semantics and
  Structure in Statistical Translation, pages 103–111, Doha, Qatar. Association for Computational
  Linguistics.
Cho, K., van Merriënboer, B., Gulcehre, C., Bahdanau, D., Bougares, F., Schwenk, H., and Bengio,
  Y. (2014b). Learning phrase representations using RNN encoder–decoder for statistical machine
  translation. In Moschitti, A., Pang, B., and Daelemans, W., editors, Proceedings of the 2014
  Conference on Empirical Methods in Natural Language Processing (EMNLP), pages 1724–1734,
  Doha, Qatar. Association for Computational Linguistics.
Chollet, F. (2019). On the measure of intelligence. CoRR, abs/1911.01547.
Chung, J., Gulcehre, C., Cho, K., and Bengio, Y. (2014). Empirical evaluation of gated recurrent
  neural networks on sequence modeling. arXiv preprint arXiv:1412.3555.
Clark, K., Khandelwal, U., Levy, O., and Manning, C. D. (2019). What does bert look at? an
  analysis of bert’s attention. In Proceedings of the 2019 ACL workshop BlackboxNLP: analyzing
  and interpreting neural networks for NLP, pages 276–286.
Cohen, J. (1960). A coefficient of agreement for nominal scales. Educational and Psychological
  Measurement, 20(1):37–46.
Dempster, A. P., Laird, N. M., and Rubin, D. B. (1977). Maximum likelihood from incomplete
  data via the em algorithm. Journal of the Royal Statistical Society. Series B (Methodological),
  39(1):1–38.
Devlin, J., Chang, M.-W., Lee, K., and Toutanova, K. (2019). Bert: Pre-training of deep bidirectional
  transformers for language understanding. In Proceedings of the 2019 conference of the North
  American chapter of the association for computational linguistics: human language technologies,

BIBLIOGRAPHY                                                                                         149

  volume 1 (long and short papers), pages 4171–4186.
Dhingra, B., Faruqui, M., Parikh, A., Chang, M.-W., Das, D., and Cohen, W. (2019a). Handling
  divergent reference texts when evaluating table-to-text generation. In Korhonen, A., Traum,
  D., and Màrquez, L., editors, Proceedings of the 57th Annual Meeting of the Association for
  Computational Linguistics, pages 4884–4895, Florence, Italy. Association for Computational
  Linguistics.
Dhingra, B., Faruqui, M., Parikh, A., Chang, M.-W., Das, D., and Cohen, W. W. (2019b). Handling
  divergent reference texts when evaluating table-to-text generation.
Dušek, O., Howcroft, D. M., and Rieser, V. (2019). Semantic noise matters for neural natural
  language generation. In van Deemter, K., Lin, C., and Takamura, H., editors, Proceedings of the
  12th International Conference on Natural Language Generation, pages 421–426, Tokyo, Japan.
  Association for Computational Linguistics.
Dušek, O. and Kasner, Z. (2020). Evaluating semantic accuracy of data-to-text generation with
  natural language inference. In Davis, B., Graham, Y., Kelleher, J., and Sripada, Y., editors,
  Proceedings of the 13th International Conference on Natural Language Generation, pages
  131–137, Dublin, Ireland. Association for Computational Linguistics.
Elman, J. L. (1990). Finding structure in time. Cognitive science, 14(2):179–211.
Erdem, E., Kuyu, M., Yagcioglu, S., Frank, A., Parcalabescu, L., Plank, B., Babii, A., Turuta, O.,
  Erdem, A., Calixto, I., Lloret, E., Apostol, E.-S., Truică, C.-O., Šandrih, B., Martinčić-Ipšić, S.,
  Berend, G., Gatt, A., and Korvel, G. (2022). Neural Natural Language Generation: A Survey on
  Multilinguality, Multimodality, Controllability and Learning. Journal of Artificial Intelligence
  Research, 73:1131–1207.
Fleiss, J. L. and Cohen, J. (1973). The equivalence of weighted kappa and the intraclass correlation
  coefficient as measures of reliability. Educational and Psychological Measurement, 33(3):613–
  619.
Freitag, M., Foster, G., Grangier, D., Ratnakar, V., Tan, Q., and Macherey, W. (2021). Experts, errors,
  and context: A large-scale study of human evaluation for machine translation. Transactions of
  the Association for Computational Linguistics, 9:1460–1474.
Ganesan, K. (2015). Rouge 2.0: Updated and improved measures for evaluation of summarization
  tasks.
Gao, H., Wu, L., Hu, P., and Xu, F. (2021). Rdf-to-text generation with graph-augmented structural
  neural encoders. In Proceedings of the Twenty-Ninth International Conference on International
  Joint Conferences on Artificial Intelligence, pages 3030–3036.
Gardent, C., Shimorina, A., Narayan, S., and Perez-Beltrachini, L. (2017a). Creating training
  corpora for NLG micro-planners. In Barzilay, R. and Kan, M.-Y., editors, Proceedings of the
  55th Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers),
  pages 179–188, Vancouver, Canada. Association for Computational Linguistics.
Gardent, C., Shimorina, A., Narayan, S., and Perez-Beltrachini, L. (2017b). The WebNLG
  challenge: Generating text from RDF data. In Proceedings of the 10th International Conference
  on Natural Language Generation, pages 124–133, Santiago de Compostela, Spain. Association
  for Computational Linguistics.
Gatt, A. and Krahmer, E. (2018). Survey of the state of the art in natural language generation: Core

BIBLIOGRAPHY                                                                                    150

  tasks, applications and evaluation. Journal of Artificial Intelligence Research, 61:65–170.
Gatt, A., Portet, F., Reiter, E., Hunter, J., Mahamood, S., Moncur, W., and Sripada, S. (2009). From
  data to text in the neonatal intensive care unit: Using nlg technology for decision support and
  information management. AI Commun., 22(3):153–186.
Gatt, A. and Reiter, E. (2009). SimpleNLG: A realisation engine for practical applications.
  In Krahmer, E. and Theune, M., editors, Proceedings of the 12th European Workshop on
  Natural Language Generation (ENLG 2009), pages 90–93, Athens, Greece. Association for
  Computational Linguistics.
Gatti, L., van der Lee, C., and Theune, M. (2018). Template-based multilingual football reports
  generation using wikidata as a knowledge base. In Proceedings of the 11th International
  Conference on Natural Language Generation, pages 183–188.
Gehrmann, S., Adewumi, T., Aggarwal, K., Ammanamanchi, P. S., Aremu, A., Bosselut, A.,
  Chandu, K. R., Clinciu, M.-A., Das, D., Dhole, K., Du, W., Durmus, E., Dušek, O., Emezue,
  C. C., Gangal, V., Garbacea, C., Hashimoto, T., Hou, Y., Jernite, Y., Jhamtani, H., Ji, Y., Jolly,
  S., Kale, M., Kumar, D., Ladhak, F., Madaan, A., Maddela, M., Mahajan, K., Mahamood, S.,
  Majumder, B. P., Martins, P. H., McMillan-Major, A., Mille, S., van Miltenburg, E., Nadeem,
  M., Narayan, S., Nikolaev, V., Niyongabo Rubungo, A., Osei, S., Parikh, A., Perez-Beltrachini,
  L., Rao, N. R., Raunak, V., Rodriguez, J. D., Santhanam, S., Sedoc, J., Sellam, T., Shaikh, S.,
  Shimorina, A., Sobrevilla Cabezudo, M. A., Strobelt, H., Subramani, N., Xu, W., Yang, D.,
  Yerukola, A., and Zhou, J. (2021a). The GEM benchmark: Natural language generation, its
  evaluation and metrics. In Proceedings of the 1st Workshop on Natural Language Generation,
  Evaluation, and Metrics (GEM 2021), pages 96–120, Online. Association for Computational
  Linguistics.
Gehrmann, S., Clark, E., and Sellam, T. (2021b). A case for better evaluation standards in nlg.
Gehrmann, S., Clark, E., and Sellam, T. (2023). Repairing the Cracked Foundation: A Survey of
  Obstacles in Evaluation Practices for Generated Text. Journal of Artificial Intelligence Research,
  77:103–166.
Gkatzia, D., Lemon, O., and Rieser, V. (2016). Natural language generation enhances human
  decision-making with uncertain information. In Proceedings of the 54th Annual Meeting of the
  Association for Computational Linguistics (Volume 2: Short Papers), pages 264–268.
Goldberg, Y. (2016). A primer on neural network models for natural language processing. J. Artif.
  Int. Res., 57(1):345–420.
Goodfellow, I., Bengio, Y., and Courville, A. (2016). Deep Learning. MIT Press. http://www.
  deeplearningbook.org.
Google Cloud (2025).           Overview of prompting strategies | generative ai on ver-
  tex ai.   https://cloud.google.com/vertex-ai/generative-ai/docs/learn/prompts/
  prompt-design-strategies.
Grattafiori, A., Dubey, A., Jauhri, A., et al. (2024). The Llama 3 herd of models.
Gu, J., Jiang, X., Shi, Z., Tan, H., Zhai, X., Xu, C., Li, W., Shen, Y., Ma, S., Liu, H., Wang, S.,
  Zhang, K., Lin, Z., Zhang, B., Ni, L., Gao, W., Wang, Y., and Guo, J. (2026). A survey on
  llm-as-a-judge. The Innovation, 7(6):101253.

BIBLIOGRAPHY                                                                                      151

Harkous, H., Groves, I., and Saffari, A. (2020). Have your text and use it too! end-to-end neural data-
  to-text generation with semantic fidelity. In Scott, D., Bel, N., and Zong, C., editors, Proceedings
  of the 28th International Conference on Computational Linguistics, pages 2410–2424, Barcelona,
  Spain (Online). International Committee on Computational Linguistics.
Hochreiter, S. and Schmidhuber, J. (1997). Long short-term memory. Neural computation,
  9(8):1735–1780.
Hornik, K., Stinchcombe, M., and White, H. (1989). Multilayer feedforward networks are universal
  approximators. Neural networks, 2(5):359–366.
Howard, J. and Ruder, S. (2018). Universal language model fine-tuning for text classification.
  In Proceedings of the 56th Annual Meeting of the Association for Computational Linguistics
  (Volume 1: Long Papers), pages 328–339.
Howcroft, D. M., Belz, A., Clinciu, M.-A., Gkatzia, D., Hasan, S. A., Mahamood, S., Mille, S.,
  van Miltenburg, E., Santhanam, S., and Rieser, V. (2020). Twenty years of confusion in human
  evaluation: NLG needs evaluation sheets and standardised definitions. In Davis, B., Graham,
  Y., Kelleher, J., and Sripada, Y., editors, Proceedings of the 13th International Conference on
  Natural Language Generation, pages 169–182, Dublin, Ireland. Association for Computational
  Linguistics.
Howcroft, D. M., Watson, L. N., Nedopas, O., and Gkatzia, D. (2024). Exploring the impact of data
  representation on neural data-to-text generation. In Mahamood, S., Minh, N. L., and Ippolito, D.,
  editors, Proceedings of the 17th International Natural Language Generation Conference, pages
  243–253, Tokyo, Japan. Association for Computational Linguistics.
Hu, E. J., Shen, Y., Wallis, P., Allen-Zhu, Z., Li, Y., Wang, S., Wang, L., and Chen, W. (2021).
  Lora: Low-rank adaptation of large language models. arXiv preprint arXiv:2106.09685.
Hu, Y., Song, K., Cho, S., Wang, X., Foroosh, H., Yu, D., and Liu, F. (2024a). Can large language
  models do analytical reasoning? arXiv preprint arXiv:2403.04031.
Hu, Y., Song, K., Cho, S., Wang, X., Foroosh, H., Yu, D., and Liu, F. (2024b). SportsMetrics:
  Blending text and numerical data to understand information fusion in LLMs. In Ku, L.-W.,
  Martins, A., and Srikumar, V., editors, Proceedings of the 62nd Annual Meeting of the Association
  for Computational Linguistics (Volume 1: Long Papers), pages 267–278, Bangkok, Thailand.
  Association for Computational Linguistics.
Huang, H., Bu, X., Zhou, H., Qu, Y., Liu, J., Yang, M., Xu, B., and Zhao, T. (2025). An empirical
  study of LLM-as-a-judge for LLM evaluation: Fine-tuned judge model is not a general substitute
  for GPT-4. In Che, W., Nabende, J., Shutova, E., and Pilehvar, M. T., editors, Findings of
  the Association for Computational Linguistics: ACL 2025, pages 5880–5895, Vienna, Austria.
  Association for Computational Linguistics.
Hunter, J., Freer, Y., Gatt, A., Reiter, E., Sripada, S., and Sykes, C. (2012). Automatic generation
  of natural language nursing shift summaries in neonatal intensive care: Bt-nurse. Artificial
  Intelligence in Medicine, 56(3):157–172.
Ito, T., van Deemter, K., and Suzuki, J. (2025). Reference-free evaluation metrics for text generation:
  A survey.
Ji, Z., Lee, N., Frieske, R., Yu, T., Su, D., Xu, Y., Ishii, E., Bang, Y. J., Madotto, A., and Fung, P.
  (2023). Survey of hallucination in natural language generation. ACM Comput. Surv., 55(12).

BIBLIOGRAPHY                                                                                   152

Jiang, A. Q., Sablayrolles, A., Roux, A., Mensch, A., Savary, B., Bamford, C., Chaplot, D. S.,
  Casas, D. d. l., Hanna, E. B., Bressand, F., et al. (2024). Mixtral of experts. arXiv preprint
  arXiv:2401.04088.
Jurafsky, D. and Martin, J. (2014). Speech and Language Processing. Always learning. Pearson.
Kale, M. and Rastogi, A. (2020). Text-to-text pre-training for data-to-text tasks. In Davis,
  B., Graham, Y., Kelleher, J., and Sripada, Y., editors, Proceedings of the 13th International
  Conference on Natural Language Generation, pages 97–102, Dublin, Ireland. Association for
  Computational Linguistics.
Kantharaj, S., Leong, R. T., Lin, X., Masry, A., Thakkar, M., Hoque, E., and Joty, S. (2022).
  Chart-to-text: A large-scale benchmark for chart summarization. In Proceedings of the 60th
  Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers),
  pages 4005–4023.
Kasner, Z. and Dušek, O. (2022). Neural pipeline for zero-shot data-to-text generation. In
  Proceedings of the 60th Annual Meeting of the Association for Computational Linguistics
  (Volume 1: Long Papers), pages 3914–3932.
Kasner, Z. and Dušek, O. (2024). Beyond traditional benchmarks: Analyzing behaviors of open
  llms on data-to-text generation. In Proceedings of the 62nd Annual Meeting of the Association
  for Computational Linguistics (Volume 1: Long Papers), pages 12045–12072.
Kasner, Z., Zouhar, V., Schmidtová, P., Kartáč, I., Onderková, K., Platek, O., Gkatzia, D., Ma-
  hamood, S., Dusek, O., and Balloccu, S. (2026). LLMs as span annotators: A comparative study
  of LLMs and humans. In Chen, P., Zouhar, V., Hu, H., Khanuja, S., Zhu, W., Haddow, B., Birch,
  A., Aji, A. F., Sennrich, R., and Hooker, S., editors, Proceedings of the First Workshop on Multi-
  lingual Multicultural Evaluation, pages 1–22, Rabat, Morocco. Association for Computational
  Linguistics.
Kawarada, M., Ishigaki, T., and Takamura, H. (2024). Prompting for numerical sequences: A case
  study on market comment generation. In Calzolari, N., Kan, M.-Y., Hoste, V., Lenci, A., Sakti, S.,
  and Xue, N., editors, Proceedings of the 2024 Joint International Conference on Computational
  Linguistics, Language Resources and Evaluation (LREC-COLING 2024), pages 13190–13200,
  Torino, Italia. ELRA and ICCL.
Kim, S., Suk, J., Longpre, S., Lin, B. Y., Shin, J., Welleck, S., Neubig, G., Lee, M., Lee, K., and
  Seo, M. (2024). Prometheus 2: An open source language model specialized in evaluating other
  language models. In Al-Onaizan, Y., Bansal, M., and Chen, Y.-N., editors, Proceedings of the
  2024 Conference on Empirical Methods in Natural Language Processing, pages 4334–4353,
  Miami, Florida, USA. Association for Computational Linguistics.
Kojima, T., Gu, S. S., Reid, M., Matsuo, Y., and Iwasawa, Y. (2022). Large language models are
  zero-shot reasoners. In Proceedings of the 36th International Conference on Neural Information
  Processing Systems, NIPS ’22, Red Hook, NY, USA. Curran Associates Inc.
Kondadadi, R., Howald, B., and Schilder, F. (2013). A Statistical NLG Framework for Aggregated
  Planning and Realization. In Schuetze, H., Fung, P., and Poesio, M., editors, Proceedings of the
  51st Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers),
  pages 1406–1415, Sofia, Bulgaria. Association for Computational Linguistics.
Langkilde, I. (2002). An empirical verification of coverage and correctness for a general-purpose

BIBLIOGRAPHY                                                                                    153

  sentence generator. In Proceedings of the international natural language generation conference,
  pages 17–24.
Langkilde, I. and Knight, K. (1998). Generation that exploits corpus-based statistical knowledge.
  In COLING 1998 Volume 1: The 17th International Conference on Computational Linguistics.
Lango, M. and Dusek, O. (2025). LLM agents implement an NLG system from scratch: Building
  interpretable rule-based RDF-to-text generators. In Potdar, S., Rojas-Barahona, L., and Montella,
  S., editors, Proceedings of the 2025 Conference on Empirical Methods in Natural Language
  Processing: Industry Track, pages 2025–2040, Suzhou (China). Association for Computational
  Linguistics.
Law, A. S., Freer, Y., Hunter, J., Logie, R. H., McIntosh, N., and Quinn, J. (2005). A comparison
  of graphical and textual presentations of time series data to support medical decision making in
  the neonatal intensive care unit. Journal of clinical monitoring and computing, 19(3):183–194.
Lebret, R., Grangier, D., and Auli, M. (2016). Neural text generation from structured data with
  application to the biography domain. In Su, J., Duh, K., and Carreras, X., editors, Proceedings of
  the 2016 Conference on Empirical Methods in Natural Language Processing, pages 1203–1213,
  Austin, Texas. Association for Computational Linguistics.
Lester, B., Al-Rfou, R., and Constant, N. (2021). The power of scale for parameter-efficient prompt
  tuning. In Moens, M.-F., Huang, X., Specia, L., and Yih, S. W.-t., editors, Proceedings of the
  2021 Conference on Empirical Methods in Natural Language Processing, pages 3045–3059,
  Online and Punta Cana, Dominican Republic. Association for Computational Linguistics.
Lewis, M., Liu, Y., Goyal, N., Ghazvininejad, M., Mohamed, A., Levy, O., Stoyanov, V., and
  Zettlemoyer, L. (2020). BART: Denoising sequence-to-sequence pre-training for natural language
  generation, translation, and comprehension. In Jurafsky, D., Chai, J., Schluter, N., and Tetreault,
  J., editors, Proceedings of the 58th Annual Meeting of the Association for Computational
  Linguistics, pages 7871–7880, Online. Association for Computational Linguistics.
Li, H., Dong, Q., Chen, J., Su, H., Zhou, Y., Ai, Q., Ye, Z., and Liu, Y. (2024a). Llms-as-judges: a
  comprehensive survey on llm-based evaluation methods. arXiv preprint arXiv:2412.05579.
Li, J., Tang, T., Zhao, W. X., Nie, J.-Y., and Wen, J.-R. (2024b). Pre-trained language models for
  text generation: A survey. ACM Comput. Surv., 56(9).
Li, X. L. and Liang, P. (2021). Prefix-tuning: Optimizing continuous prompts for generation. In
  Zong, C., Xia, F., Li, W., and Navigli, R., editors, Proceedings of the 59th Annual Meeting of
  the Association for Computational Linguistics and the 11th International Joint Conference on
  Natural Language Processing (Volume 1: Long Papers), pages 4582–4597, Online. Association
  for Computational Linguistics.
Liang, P., Jordan, M., and Klein, D. (2009). Learning Semantic Correspondences with Less
  Supervision. In Su, K.-Y., Su, J., Wiebe, J., and Li, H., editors, Proceedings of the Joint
  Conference of the 47th Annual Meeting of the ACL and the 4th International Joint Conference
  on Natural Language Processing of the AFNLP, pages 91–99, Suntec, Singapore. Association
  for Computational Linguistics.
Lin, C.-Y. (2004). ROUGE: A package for automatic evaluation of summaries. In Text Summariza-
  tion Branches Out, pages 74–81, Barcelona, Spain. Association for Computational Linguistics.
Liu, Y., Iter, D., Xu, Y., Wang, S., Xu, R., and Zhu, C. (2023). G-eval: Nlg evaluation using gpt-4

BIBLIOGRAPHY                                                                                      154

  with better human alignment. In Proceedings of the 2023 conference on empirical methods in
  natural language processing, pages 2511–2522.
Liu, Y., Ott, M., Goyal, N., Du, J., Joshi, M., Chen, D., Levy, O., Lewis, M., Zettlemoyer, L., and
  Stoyanov, V. (2019). Roberta: A robustly optimized bert pretraining approach. arXiv preprint
  arXiv:1907.11692.
Lommel, A. R., Burchardt, A., and Uszkoreit, H. (2013). Multidimensional quality metrics: a
  flexible system for assessing translation quality. In Proceedings of Translating and the Computer
  35, London, UK. Aslib.
Mahamood, S., Bradshaw, W., and Reiter, E. (2014). Generating annotated graphs using the nlg
  pipeline architecture. In Proceedings of the 8th International Natural Language Generation
  Conference (INLG), pages 123–127.
Mahamood, S. and Reiter, E. (2011). Generating affective natural language for parents of neonatal
  infants. In Proceedings of the 13th European Workshop on Natural Language Generation, pages
  12–21.
Mahapatra, J., Naskar, S. K., and Bandyopadhyay, S. (2016). Statistical Natural Language Genera-
  tion from Tabular Non-textual Data. In Isard, A., Rieser, V., and Gkatzia, D., editors, Proceedings
  of the 9th International Natural Language Generation conference, pages 143–152, Edinburgh,
  UK. Association for Computational Linguistics.
Maynez, J., Narayan, S., Bohnet, B., and McDonald, R. (2020). On faithfulness and factuality
  in abstractive summarization. In Jurafsky, D., Chai, J., Schluter, N., and Tetreault, J., editors,
  Proceedings of the 58th Annual Meeting of the Association for Computational Linguistics, pages
  1906–1919, Online. Association for Computational Linguistics.
Mehri, S. and Eskenazi, M. (2020). USR: An unsupervised and reference free evaluation metric for
  dialog generation. In Jurafsky, D., Chai, J., Schluter, N., and Tetreault, J., editors, Proceedings
  of the 58th Annual Meeting of the Association for Computational Linguistics, pages 681–707,
  Online. Association for Computational Linguistics.
Mikolov, T., Chen, K., Corrado, G., and Dean, J. (2013a). Efficient estimation of word representa-
  tions in vector space. arXiv preprint arXiv:1301.3781.
Mikolov, T., Karafiát, M., Burget, L., Černocký, J., and Khudanpur, S. (2010). Recurrent neural
  network based language model. In Interspeech 2010, pages 1045–1048.
Mikolov, T., Yih, W.-t., and Zweig, G. (2013b). Linguistic regularities in continuous space word
  representations. In Proceedings of the 2013 conference of the north american chapter of the
  association for computational linguistics: Human language technologies, pages 746–751.
Min, S., Krishna, K., Lyu, X., Lewis, M., Yih, W.-t., Koh, P., Iyyer, M., Zettlemoyer, L., and
  Hajishirzi, H. (2023). FActScore: Fine-grained atomic evaluation of factual precision in long
  form text generation. In Bouamor, H., Pino, J., and Bali, K., editors, Proceedings of the
  2023 Conference on Empirical Methods in Natural Language Processing, pages 12076–12100,
  Singapore. Association for Computational Linguistics.
Moramarco, F., Papadopoulos Korfiatis, A., Perera, M., Juric, D., Flann, J., Reiter, E., Belz, A., and
  Savkov, A. (2022). Human evaluation and correlation with automatic metrics in consultation
  note generation. In Muresan, S., Nakov, P., and Villavicencio, A., editors, Proceedings of the
  60th Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers),

BIBLIOGRAPHY                                                                                      155

  pages 5739–5754, Dublin, Ireland. Association for Computational Linguistics.
Murakami, S., Watanabe, A., Miyazawa, A., Goshima, K., Yanase, T., Takamura, H., and Miyao,
  Y. (2017). Learning to generate market comments from stock prices. In Barzilay, R. and Kan,
  M.-Y., editors, Proceedings of the 55th Annual Meeting of the Association for Computational
  Linguistics (Volume 1: Long Papers), pages 1374–1384, Vancouver, Canada. Association for
  Computational Linguistics.
Narayan, S., Cohen, S. B., and Lapata, M. (2018). Don’t give me the details, just the summary!
  topic-aware convolutional neural networks for extreme summarization. In Riloff, E., Chiang,
  D., Hockenmaier, J., and Tsujii, J., editors, Proceedings of the 2018 Conference on Empirical
  Methods in Natural Language Processing, pages 1797–1807, Brussels, Belgium. Association for
  Computational Linguistics.
Novikova, J., Dušek, O., and Rieser, V. (2017). The E2E dataset: New challenges for end-to-end
  generation. In Jokinen, K., Stede, M., DeVault, D., and Louis, A., editors, Proceedings of
  the 18th Annual SIGdial Meeting on Discourse and Dialogue, pages 201–206, Saarbrücken,
  Germany. Association for Computational Linguistics.
O’Hare, R. (2025). Evaluation of Table-to-Text. Unpublished BSc dissertation, University of
  Aberdeen.
Osuji, C. C., Mille, S., Andrade, M., Adkins, J., O’Connell, O., Dhonnchadha, E. U., Heffernan, B.,
  Nic an tSaoir, F., Belz, A., Ferreira, T. C., et al. (2026). Llm multi-agent systems for long triple
  set data-to-text generation. In Findings of the Association for Computational Linguistics: ACL
  2026, pages 34261–34275.
Ouyang, L., Wu, J., Jiang, X., Almeida, D., Wainwright, C., Mishkin, P., Zhang, C., Agarwal,
  S., Slama, K., Ray, A., Schulman, J., Hilton, J., Kelton, F., Miller, L., Simens, M., Askell, A.,
  Welinder, P., Christiano, P. F., Leike, J., and Lowe, R. (2022). Training language models to follow
  instructions with human feedback. In Koyejo, S., Mohamed, S., Agarwal, A., Belgrave, D., Cho,
  K., and Oh, A., editors, Advances in Neural Information Processing Systems, volume 35, pages
  27730–27744. Curran Associates, Inc.
Pagnoni, A., Balachandran, V., and Tsvetkov, Y. (2021). Understanding factuality in abstractive
  summarization with FRANK: A benchmark for factuality metrics. In Toutanova, K., Rumshisky,
  A., Zettlemoyer, L., Hakkani-Tur, D., Beltagy, I., Bethard, S., Cotterell, R., Chakraborty, T., and
  Zhou, Y., editors, Proceedings of the 2021 Conference of the North American Chapter of the
  Association for Computational Linguistics: Human Language Technologies, pages 4812–4829,
  Online. Association for Computational Linguistics.
Panickssery, A., Bowman, S. R., and Feng, S. (2024). Llm evaluators recognize and favor their own
  generations. In The Thirty-eighth Annual Conference on Neural Information Processing Systems.
Papineni, K., Roukos, S., Ward, T., and Zhu, W.-J. (2002). Bleu: a method for automatic evaluation
  of machine translation. In Proceedings of the 40th Annual Meeting of the Association for
  Computational Linguistics, pages 311–318, Philadelphia, Pennsylvania, USA. Association for
  Computational Linguistics.
Parikh, A., Wang, X., Gehrmann, S., Faruqui, M., Dhingra, B., Yang, D., and Das, D. (2020).
  ToTTo: A controlled table-to-text generation dataset. In Proceedings of the 2020 Conference
  on Empirical Methods in Natural Language Processing (EMNLP), pages 1173–1186, Online.

BIBLIOGRAPHY                                                                                        156

  Association for Computational Linguistics.
Pauws, S. C., Gatt, A., Krahmer, E. J., and Reiter, E. (2018). Making effective use of healthcare
  data using data-to-text technology. In Data Science for Healthcare.
Pennington, J., Socher, R., and Manning, C. (2014). GloVe: Global vectors for word representation.
  In Moschitti, A., Pang, B., and Daelemans, W., editors, Proceedings of the 2014 Conference on
  Empirical Methods in Natural Language Processing (EMNLP), pages 1532–1543, Doha, Qatar.
  Association for Computational Linguistics.
Popović, M. (2015). chrF: character n-gram F-score for automatic MT evaluation. In Bojar,
  O., Chatterjee, R., Federmann, C., Haddow, B., Hokamp, C., Huck, M., Logacheva, V., and
  Pecina, P., editors, Proceedings of the Tenth Workshop on Statistical Machine Translation, pages
  392–395, Lisbon, Portugal. Association for Computational Linguistics.
Portet, F., Reiter, E., Gatt, A., Hunter, J., Sripada, S., Freer, Y., and Sykes, C. (2009). Automatic
  generation of textual summaries from neonatal intensive care data. Artificial Intelligence,
  173(7):789–816.
Puduppully, R., Dong, L., and Lapata, M. (2019). Data-to-text generation with content selection
  and planning. Proceedings of the AAAI Conference on Artificial Intelligence, 33(01):6908–6915.
Puduppully, R. and Lapata, M. (2021). Data-to-text generation with macro planning. Transactions
  of the Association for Computational Linguistics, 9:510–527.
Qwen, :, Yang, A., Yang, B., Zhang, B., Hui, B., Zheng, B., Yu, B., Li, C., Liu, D., Huang, F., Wei,
  H., Lin, H., Yang, J., Tu, J., Zhang, J., Yang, J., Yang, J., Zhou, J., Lin, J., Dang, K., Lu, K., Bao,
  K., Yang, K., Yu, L., Li, M., Xue, M., Zhang, P., Zhu, Q., Men, R., Lin, R., Li, T., Tang, T., Xia,
  T., Ren, X., Ren, X., Fan, Y., Su, Y., Zhang, Y., Wan, Y., Liu, Y., Cui, Z., Zhang, Z., and Qiu, Z.
  (2025). Qwen2.5 technical report.
Radford, A., Narasimhan, K., Salimans, T., Sutskever, I., et al. (2018). Improving language
  understanding by generative pre-training.
Radford, A., Wu, J., Child, R., Luan, D., Amodei, D., Sutskever, I., et al. (2019). Language models
  are unsupervised multitask learners. OpenAI blog, 1(8):9.
Raffel, C., Shazeer, N., Roberts, A., Lee, K., Narang, S., Matena, M., Zhou, Y., Li, W., and Liu, P. J.
  (2020). Exploring the limits of transfer learning with a unified text-to-text transformer. Journal
  of machine learning research, 21(140):1–67.
Ravichander, A., Ghela, S., Wadden, D., and Choi, Y. (2025). HALoGEN: Fantastic LLM
  hallucinations and where to find them. In Che, W., Nabende, J., Shutova, E., and Pilehvar, M. T.,
  editors, Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics
  (Volume 1: Long Papers), pages 1402–1425, Vienna, Austria. Association for Computational
  Linguistics.
Rebuffel, C., Scialom, T., Soulier, L., Piwowarski, B., Lamprier, S., Staiano, J., Scoutheeten,
  G., and Gallinari, P. (2021). Data-QuestEval: A referenceless metric for data-to-text semantic
  evaluation. In Moens, M.-F., Huang, X., Specia, L., and Yih, S. W.-t., editors, Proceedings of
  the 2021 Conference on Empirical Methods in Natural Language Processing, pages 8029–8036,
  Online and Punta Cana, Dominican Republic. Association for Computational Linguistics.
Rebuffel, C., Soulier, L., Scoutheeten, G., and Gallinari, P. (2020). A hierarchical model for
  data-to-text generation. In Advances in Information Retrieval: 42nd European Conference on IR

BIBLIOGRAPHY                                                                                    157

  Research, ECIR 2020, Lisbon, Portugal, April 14–17, 2020, Proceedings, Part I, volume 12035
  of Lecture Notes in Computer Science, pages 65–80. Springer Nature Switzerland.
Reiter, E. (2007). An architecture for data-to-text systems. In Busemann, S., editor, Proceedings of
  the Eleventh European Workshop on Natural Language Generation (ENLG 07), pages 97–104,
  Saarbrücken, Germany. DFKI GmbH.
Reiter, E. (2025). Natural language generation. Springer.
Reiter, E. and Dale, R. (2000). Building Natural-Language Generation Systems. Cambridge
  University Press, United Kingdom.
Reiter, E., Gatt, A., Portet, F., and Van Der Meulen, M. (2008). The importance of narrative and
  other lessons from an evaluation of an nlg system that summarises clinical data. In Proceedings
  of the Fifth International Natural Language Generation Conference, pages 147–156.
Rothe, S., Narayan, S., and Severyn, A. (2020). Leveraging pre-trained checkpoints for sequence
  generation tasks. Transactions of the Association for Computational Linguistics, 8:264–280.
Rumelhart, D. E., Hinton, G. E., and Williams, R. J. (1985). Learning internal representations by
  error propagation. Technical report.
Sai, A. B., Mohankumar, A. K., and Khapra, M. M. (2022). A survey of evaluation metrics used
  for nlg systems. ACM Comput. Surv., 55(2).
Schmidtova, P., Mahamood, S., Balloccu, S., Dusek, O., Gatt, A., Gkatzia, D., Howcroft, D. M.,
  Platek, O., and Sivaprasad, A. (2024). Automatic metrics in natural language generation: A
  survey of current evaluation practices. In Mahamood, S., Minh, N. L., and Ippolito, D., editors,
  Proceedings of the 17th International Natural Language Generation Conference, pages 557–583,
  Tokyo, Japan. Association for Computational Linguistics.
Schneider, P., Schopf, T., Vladika, J., Galkin, M., Simperl, E., and Matthes, F. (2022). A decade
  of knowledge graphs in natural language processing: A survey. In He, Y., Ji, H., Li, S., Liu, Y.,
  and Chang, C.-H., editors, Proceedings of the 2nd Conference of the Asia-Pacific Chapter of
  the Association for Computational Linguistics and the 12th International Joint Conference on
  Natural Language Processing (Volume 1: Long Papers), pages 601–614, Online only. Association
  for Computational Linguistics.
See, A., Liu, P. J., and Manning, C. D. (2017). Get to the point: Summarization with pointer-
  generator networks. In Barzilay, R. and Kan, M.-Y., editors, Proceedings of the 55th Annual
  Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), pages
  1073–1083, Vancouver, Canada. Association for Computational Linguistics.
Sellam, T., Das, D., and Parikh, A. (2020). BLEURT: Learning robust metrics for text generation.
  In Proceedings of the 58th Annual Meeting of the Association for Computational Linguistics,
  pages 7881–7892, Online. Association for Computational Linguistics.
Sennrich, R., Haddow, B., and Birch, A. (2016). Neural machine translation of rare words with
  subword units. In Erk, K. and Smith, N. A., editors, Proceedings of the 54th Annual Meeting
  of the Association for Computational Linguistics (Volume 1: Long Papers), pages 1715–1725,
  Berlin, Germany. Association for Computational Linguistics.
Sheng, S., Xu, Y., Fu, L., Ding, J., Zhou, L., Wang, X., and Zhou, C. (2024). Is reference necessary
  in the evaluation of nlg systems? when and where? In Proceedings of the 2024 Conference of the
  North American Chapter of the Association for Computational Linguistics: Human Language

BIBLIOGRAPHY                                                                                    158

  Technologies (Volume 1: Long Papers), pages 8580–8596.
Sitompul, O. S., Nababan, E. B., Arisandi, D., Aulia, I., and Wijaya, H. (2021). Template-Based
  Natural Language Generation in Interpreting Laboratory Blood Test. 48(1).
Smiley, C., Plachouras, V., Schilder, F., Bretz, H., Leidner, J. L., and Song, D. (2016). When to
  plummet and when to soar: Corpus based verb selection for natural language generation. In
  Proceedings of the 9th International Natural Language Generation conference, pages 36–39.
Smith, A. L., Greaves, F., and Panch, T. (2023). Hallucination or confabulation? neuroanatomy as
  metaphor in large language models. PLOS Digital Health, 2(11):e0000388.
Song, H., Su, H., Shalyminov, I., Cai, J., and Mansour, S. (2024). FineSurE: Fine-grained
  summarization evaluation using LLMs. In Ku, L.-W., Martins, A., and Srikumar, V., editors,
  Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics
  (Volume 1: Long Papers), pages 906–922, Bangkok, Thailand. Association for Computational
  Linguistics.
Sripada, S., Reiter, E., Hunter, J., and Yu, J. (2002). Sumtime-meteo: Parallel corpus of naturally
  occurring forecast texts and weather data. Computing Science Department, University of
  Aberdeen, Aberdeen, Scotland, Tech. Rep. AUCS/TR0201.
Sripada, S. G., Reiter, E., Davy, I., and Nilssen, K. (2004). Lessons from deploying nlg technology
  for marine weather forecast text generation. In Proceedings of the 16th European Conference on
  Artificial Intelligence, ECAI’04, page 760–764, NLD. IOS Press.
Stevens-Guille, S., Maskharashvili, A., Isard, A., Li, X., and White, M. (2020). Neural nlg for
  methodius: From rst meaning representations to texts. In Proceedings of the 13th International
  Conference on Natural Language Generation, pages 306–315.
Su, Y., Vandyke, D., Wang, S., Fang, Y., and Collier, N. (2021). Plan-then-generate: Controlled data-
  to-text generation via planning. In Findings of the Association for Computational Linguistics:
  EMNLP 2021, pages 895–909.
Sui, Y., Zhou, M., Zhou, M., Han, S., and Zhang, D. (2024). Table meets llm: Can large language
  models understand structured table data? a benchmark and empirical study. In Proceedings of
  the 17th ACM International Conference on Web Search and Data Mining, WSDM ’24, page
  645–654, New York, NY, USA. Association for Computing Machinery.
Sundararajan, B., Sripada, S., and Reiter, E. (2022). Error analysis of ToTTo table-to-text neural
  NLG models. In Proceedings of the 2nd Workshop on Natural Language Generation, Evaluation,
  and Metrics (GEM), pages 456–470, Abu Dhabi, United Arab Emirates (Hybrid). Association
  for Computational Linguistics.
Sundararajan, B., Sripada, S., and Reiter, E. (2025). Input matters: Evaluating input structure’s
  impact on LLM summaries of sports play-by-play. In Flek, L., Narayan, S., Phuong, L. H., and
  Pei, J., editors, Proceedings of the 18th International Natural Language Generation Conference,
  pages 795–809, Hanoi, Vietnam. Association for Computational Linguistics.
Sundararajan, B., Sripada, Y., and Reiter, E. (2024). Improving factual accuracy of neural table-to-
  text output by addressing input problems in ToTTo. In Duh, K., Gomez, H., and Bethard, S.,
  editors, Proceedings of the 2024 Conference of the North American Chapter of the Association
  for Computational Linguistics: Human Language Technologies (Volume 1: Long Papers), pages
  7350–7376, Mexico City, Mexico. Association for Computational Linguistics.

BIBLIOGRAPHY                                                                                       159

Sundermeyer, M., Schlüter, R., and Ney, H. (2012). Lstm neural networks for language modeling.
  In Interspeech, volume 2012, pages 194–197.
Sutskever, I., Martens, J., and Hinton, G. E. (2011). Generating text with recurrent neural networks.
  In Proceedings of the 28th international conference on machine learning (ICML-11), pages
  1017–1024.
Sutskever, I., Vinyals, O., and Le, Q. V. (2014). Sequence to sequence learning with neural networks.
  Advances in neural information processing systems, 27.
Tang, X., Fabbri, A., Li, H., Mao, Z., Adams, G., Wang, B., Celikyilmaz, A., Mehdad, Y., and
  Radev, D. (2022). Investigating crowdsourcing protocols for evaluating the factual consistency
  of summaries. In Carpuat, M., de Marneffe, M.-C., and Meza Ruiz, I. V., editors, Proceedings of
  the 2022 Conference of the North American Chapter of the Association for Computational Lin-
  guistics: Human Language Technologies, pages 5680–5692, Seattle, United States. Association
  for Computational Linguistics.
Thomson, C. (2022). Complex Data-to-Text. PhD thesis, University of Aberdeen.
Thomson, C., González Corbelle, J., and Belz, A. (2026). Process standardisation for human
  evaluation of NLP system outputs. In Mille, S., Gehrmann, S., Schmidtová, P., Dušek, O.,
  Fadaee, M., Lo, K., Santus, E., and Stanovsky, G., editors, Proceedings of the Fifth Workshop
  on Generation, Evaluation and Metrics (GEM), pages 704–717, San Diego, California, USA.
  Association for Computational Linguistics.
Thomson, C. and Reiter, E. (2020). A gold standard methodology for evaluating accuracy in
  data-to-text systems. In Proceedings of the 13th International Conference on Natural Language
  Generation, pages 158–168, Dublin, Ireland. Association for Computational Linguistics.
Thomson, C. and Reiter, E. (2021). Generation challenges: Results of the accuracy evaluation shared
  task. In Proceedings of the 14th International Conference on Natural Language Generation,
  pages 240–248, Aberdeen, Scotland, UK. Association for Computational Linguistics.
Thomson, C., Reiter, E., and Sripada, S. (2020a). SportSett:basketball - a robust and maintainable
  data-set for natural language generation. In Proceedings of the Workshop on Intelligent Infor-
  mation Processing and Natural Language Generation, pages 32–40, Santiago de Compostela,
  Spain. Association for Computational Lingustics.
Thomson, C., Reiter, E., and Sundararajan, B. (2023). Evaluating factual accuracy in complex
  data-to-text. Computer Speech & Language, 80:101482.
Thomson, C., Zhao, Z., and Sripada, S. (2020b). Studying the impact of filling information gaps on
  the output quality of neural data-to-text. In Proceedings of the 13th International Conference on
  Natural Language Generation, pages 35–40.
Together AI (2025). Together ai api documentation. https://api.together.xyz/.
Touvron, H., Lavril, T., Izacard, G., Martinet, X., Lachaux, M.-A., Lacroix, T., Rozière, B., Goyal,
  N., Hambro, E., Azhar, F., et al. (2023). Llama: Open and efficient foundation language models.
  arXiv preprint arXiv:2302.13971.
Tunstall, L., von Werra, L., and Wolf, T. (2022). Natural Language Processing with Transformers:
  Building Language Applications with Hugging Face. O’Reilly Media, Incorporated.
Turner, R., Sripada, S., Reiter, E., and Davy, I. (2008a). Building a parallel spatio-temporal data-text
  corpus for summary generation. In Proceedings of the LREC2008 Workshop on Methodologies

BIBLIOGRAPHY                                                                                     160

  and Resources for Processing Spatial Language.
Turner, R., Sripada, S., Reiter, E., and Davy, I. P. (2008b). Selecting the Content of Textual
  Descriptions of Geographically Located Events in Spatio-Temporal Weather Data. In Ellis, R.,
  Allen, T., and Petridis, M., editors, Applications and Innovations in Intelligent Systems XV, pages
  75–88. Springer London, London.
Upadhyay, A. and Massie, S. (2022). Content type profiling of data-to-text generation datasets.
  In Calzolari, N., Huang, C.-R., Kim, H., Pustejovsky, J., Wanner, L., Choi, K.-S., Ryu, P.-M.,
  Chen, H.-H., Donatelli, L., Ji, H., Kurohashi, S., Paggio, P., Xue, N., Kim, S., Hahm, Y., He, Z.,
  Lee, T. K., Santus, E., Bond, F., and Na, S.-H., editors, Proceedings of the 29th International
  Conference on Computational Linguistics, pages 5770–5782, Gyeongju, Republic of Korea.
  International Committee on Computational Linguistics.
van der Lee, C., Gatt, A., van Miltenburg, E., Wubben, S., and Krahmer, E. (2019). Best practices
  for the human evaluation of automatically generated text. In van Deemter, K., Lin, C., and
  Takamura, H., editors, Proceedings of the 12th International Conference on Natural Language
  Generation, pages 355–368, Tokyo, Japan. Association for Computational Linguistics.
van Miltenburg, E., Clinciu, M., Dušek, O., Gkatzia, D., Inglis, S., Leppänen, L., Mahamood, S.,
  Manning, E., Schoch, S., Thomson, C., and Wen, L. (2021). Underreporting of errors in NLG
  output, and what to do about it. In Proceedings of the 14th International Conference on Natural
  Language Generation, pages 140–153, Aberdeen, Scotland, UK. Association for Computational
  Linguistics.
Vaswani, A., Shazeer, N., Parmar, N., Uszkoreit, J., Jones, L., Gomez, A. N., Kaiser, L. u., and
  Polosukhin, I. (2017). Attention is all you need. In Guyon, I., Luxburg, U. V., Bengio, S., Wallach,
  H., Fergus, R., Vishwanathan, S., and Garnett, R., editors, Advances in Neural Information
  Processing Systems, volume 30. Curran Associates, Inc.
Walker, M. A., Rambow, O., and Rogati, M. (2001). SPoT: A Trainable Sentence Planner. In
  Second Meeting of the North American Chapter of the Association for Computational Linguistics.
Wang, F., Xu, Z., Szekely, P., and Chen, M. (2022). Robust (controlled) table-to-text generation with
  structure-aware equivariance learning. In Carpuat, M., de Marneffe, M.-C., and Meza Ruiz, I. V.,
  editors, Proceedings of the 2022 Conference of the North American Chapter of the Association
  for Computational Linguistics: Human Language Technologies, pages 5037–5048, Seattle,
  United States. Association for Computational Linguistics.
Wang, H. (2019). Revisiting challenges in data-to-text generation with fact grounding. In van
  Deemter, K., Lin, C., and Takamura, H., editors, Proceedings of the 12th International Conference
  on Natural Language Generation, pages 311–322, Tokyo, Japan. Association for Computational
  Linguistics.
Wiseman, S., Shieber, S., and Rush, A. (2017a). Challenges in data-to-document generation. In
  Proceedings of the 2017 Conference on Empirical Methods in Natural Language Processing,
  pages 2253–2263, Copenhagen, Denmark. Association for Computational Linguistics.
Wiseman, S., Shieber, S. M., and Rush, A. M. (2017b). Challenges in data-to-document generation.
Workshop, B. (2024). Bloom: A 176b-parameter open-access multilingual language model. Journal
  of Machine Learning Research, 25(422):1–74.
Workshop, B., Scao, T. L., Fan, A., Akiki, C., Pavlick, E., Ilić, S., Hesslow, D., Castagné, R.,

BIBLIOGRAPHY                                                                                    161

  Luccioni, A. S., Yvon, F., et al. (2022). Bloom: A 176b-parameter open-access multilingual
  language model. arXiv preprint arXiv:2211.05100.
Yang, Q. A., Yang, B., Zhang, B., Hui, B., Zheng, B., Yu, B., Li, C., Liu, D., Huang, F., Dong, G.,
  Wei, H., Lin, H., Yang, J., Tu, J., Zhang, J., Yang, J., Yang, J., Zhou, J., Lin, J., Dang, K., Lu,
  K., Bao, K., Yang, K., Yu, L., Li, M., Xue, M., Zhang, P., Zhu, Q., Men, R., Lin, R., Li, T., Xia,
  T., Ren, X., Ren, X., Fan, Y., Su, Y., Zhang, Y.-C., Wan, Y., Liu, Y., Cui, Z., Zhang, Z., Qiu, Z.,
  Quan, S., and Wang, Z. (2024). Qwen2.5 technical report. ArXiv, abs/2412.15115.
Ye, J., Wang, Y., Huang, Y., Chen, D., Zhang, Q., Moniz, N., Gao, T., Geyer, W., Huang, C., Chen,
  P.-Y., et al. (2025). Justice or prejudice? quantifying biases in llm-as-a-judge. In International
  Conference on Learning Representations, volume 2025, pages 102351–102390.
Zhang, T., Kishore, V., Wu, F., Weinberger, K. Q., and Artzi, Y. (2019). Bertscore: Evaluating text
  generation with BERT. CoRR, abs/1904.09675.
Zheng, L., Chiang, W.-L., Sheng, Y., Zhuang, S., Wu, Z., Zhuang, Y., Lin, Z., Li, Z., Li, D., Xing,
  E. P., Zhang, H., Gonzalez, J. E., and Stoica, I. (2023). Judging llm-as-a-judge with mt-bench
  and chatbot arena. In Proceedings of the 37th International Conference on Neural Information
  Processing Systems, NIPS ’23, Red Hook, NY, USA. Curran Associates Inc.
Zhu, F., Li, M., Xiao, J., Feng, F., Wang, C., and Chua, T. S. (2023). Soargraph: Numerical
  reasoning over financial table-text data via semantic-oriented hierarchical graphs. In Companion
  Proceedings of the ACM Web Conference 2023, WWW ’23 Companion, page 1236–1244, New
  York, NY, USA. Association for Computing Machinery.

Appendix A


Supplementary Details for Chapter 5

A.1      LATTICE Model Details
In the pilot study (Section 5.1.3), this study also fine-tuned BART-base and a T5-base model with
LATTICE (Wang et al., 2022) on ToTTo to explore the source of the errors. LATTICE changes
the Transformer’s attention mechanism so that tokens from the same row or column stay related
when the table is linearised. Tables A.1 and A.2 show the manual error analysis for BART-base and
T5-base with LATTICE, alongside T5-base and T5-large from the pilot study.

        CATEGORY                   T5-base    T5-large   BART-base      T5-base + LATTICE
        NO ERROR                     358        450          379                406
        OMISSIONS                    272        218          236                221
        ERRORS                       124         86          139                127

        TOTAL COUNT                  754        754          754                754

      Table A.1: Sample-level counts. Manual error Analysis of the model outputs for Politics
      domain of ToTTo Validation set. This table has the count of the samples with errors.

         CATEGORY                 T5-base    T5-large    BART-base     T5-base + LATTICE
         WORD                        62         31           63                 55
         NAME                        13         12           41                 23
         DATE_DIMEN                  7           6           18                 10
         NUMBER                      12          5           11                 6
         OTHER                       5           2           2                  11
         CONTEXT                     13         16           16                 15
         ADDITION                    2           2           2                  2
         NON-ENGLISH                 20         21           0                  17

         TOTAL ERROR                134         95          153                139

      Table A.2: Counts of individual errors by error category for T5-base, T5-large, and the
      additional models (BART and T5-base with LATTICE) on ToTTo. Each output can contain
      more than one error.

      The manual error annotation of the outputs for all 754 Politics inputs showed that this model
change did not reduce the factual errors (Table A.1). T5-base with LATTICE produced errors for
127 inputs, compared with 124 for T5-base, and BART-base produced errors for 139. BART-base

A.2. I NPUT T RANSFORMATION                                                                     163

produced no NON-ENGLISH errors, whereas the three T5 models produced 17 to 21 (Table A.2).
This points to the T5 tokenisation, not the input, as the source of these errors. The main study
(Section 5.3) focuses on correcting the input rather than comparing models, so adding BART-base
and T5-base with LATTICE would not give a meaningful comparison, and the analysis in Chapter 5
continues with T5-base and T5-large.

A.2     Input Transformation
This section gives the sub-procedures that the main procedure (Algorithm 1) calls in Section 5.3.2.

Algorithm 2 Check whether a table is within the row and column limits
Input: Tabular data T
Output: True if the table is within the limits, false otherwise


 1: Set the maximum row limit to 20 and the maximum column limit to 10.
 2: return true if T is within these limits, and false otherwise.



Algorithm 3 Identify the order of leader names in the title and table rows
Input: Tabular data T and title metadata
Output: The leader name from the title and the ordered list of leader names


 1: Check the title for a leader name and scan the rows to collect the leader names in order.


 2: Scenario 1: the leader name is in the title. Record the title leader name first, then the leader
    names from the rows, and return both.
 3: Scenario 2: the leader name is not in the title but appears in the rows. Record that the title
    has no leader name, then record the leader names from the rows, and return both.
 4: Scenario 3: the leader name is in neither the title nor the rows. Return that no leader name
    was found.


Algorithm 4 Split non-atomic cells
Input: Tabular data T
Output: Tabular data with atomic cell values, and a flag indicating whether T was transformed


 1: Set transformedInput to false.
 2: For each non-atomic cell, separate its values so that each atomic value occupies an individual
    cell, adding rows or columns as required.
 3: If any cell was split, set transformedInput to true.
 4: return the transformed tabular data and transformedInput.

A.2. I NPUT T RANSFORMATION                                                                        164

Algorithm 5 Flatten nested headers and realign misaligned headers
Input: Tabular data T
Output: Tabular data with flat, aligned headers, and a flag indicating whether T was transformed


 1: Set transformedInput to false.
 2: For each nested or misaligned header, flatten or realign it so that it aligns with the corresponding
    values.
 3: If any header was changed, set transformedInput to true.
 4: return the transformed tabular data and transformedInput.



Algorithm 6 Include missing cell values and headers
Input: Tabular data T
Output: Tabular data with missing values or headers included, and a flag indicating whether T
    was transformed


 1: Set transformedInput to false.
 2: For each row with missing cells or headers, include the values from the neighbouring cells or
    headers in the corresponding ToTTo source table.
 3: If any cells or headers were included, set transformedInput to true.
 4: return the transformed tabular data and transformedInput.



Algorithm 7 Replace symbols, uninformative headers, and party abbreviations
Input: Tabular data T
Output: Tabular data with explicit semantic labels and expanded party names, and a flag indicating
    whether T was transformed


 1: Set transformedInput to false.
 2: For each domain-specific symbol or uninformative header, replace it with an explicit semantic
    label.
 3: For each party abbreviation, replace it with the full party name.
 4: If any cell or header was replaced, set transformedInput to true.
 5: return the transformed tabular data and transformedInput.

Appendix B


Supplementary details for Chapter 6

B.1      NBA Teams
The NBA has 30 teams, and the summaries and examples in Chapter 6 refer to them by nickname
without the city, such as the Lakers for the Los Angeles Lakers. Table B.1 lists the full team names
for clarity.

           Atlanta Hawks            Houston Rockets               Oklahoma City Thunder
           Boston Celtics           Indiana Pacers                Orlando Magic
           Brooklyn Nets            LA Clippers                   Philadelphia 76ers
           Charlotte Hornets        Los Angeles Lakers            Phoenix Suns
           Chicago Bulls            Memphis Grizzlies             Portland Trail Blazers
           Cleveland Cavaliers      Miami Heat                    Sacramento Kings
           Dallas Mavericks         Milwaukee Bucks               San Antonio Spurs
           Denver Nuggets           Minnesota Timberwolves        Toronto Raptors
           Detroit Pistons          New Orleans Pelicans          Utah Jazz
           Golden State Warriors    New York Knicks               Washington Wizards

      Table B.1: The 30 NBA teams. Game summaries usually refer to a team by its nickname, such
      as the Hawks for the Atlanta Hawks.


B.2      Summary Generation Prompt
All three input structures used the same generation prompt except for the opening paragraph. Fig-
ure B.1 shows the full prompt for JSON input and the opening paragraphs for row and unstructured
input.
      The main study used this prompt to generate all 180 summaries (30 games × 2 models × 3
input structures). The prompt explains the input structure to the model and asks it to follow specific
instructions, such as selecting the four most significant moments in each quarter, writing 450 words,
not calculating total points, and using only the game data. Section 6.5.3 discusses how well the
models followed these instructions.

B.2. S UMMARY G ENERATION P ROMPT                                                                    166

  Prompt for play-by-play summary generation (JSON input)

 You are a professional basketball reporter hired by my company to cover NBA games. You
  are provided with NBA play-by-play data in JSON format, which includes structured team
  information and a chronological list of plays. Each play entry contains key details such as time
  remaining, the team involved, play description, event type, player names, and score updates.

 Your task is to analyse the data and identify the four most significant moments in each quarter,
  key scoring plays, momentum shifts, lead changes, game ties, and clutch performances.
  Prioritise impactful events such as three-pointers, layups, dunks, free throws, and possessions
  immediately following turnovers or rebounds. Ignore minor plays that do not significantly
  influence the game’s flow.

 Write a fluent, engaging, and objective game summary of exactly 450 words, structured
  around these defining moments. The narrative should clearly convey why these moments
  were significant, seamlessly integrating them into the game’s overall storyline. It should flow
  naturally from start to finish, capturing the game’s pace and intensity.

  Mention the final score and quarter-ending scores for context, but do not rigidly structure
  the summary by time. Discuss key players in relation to the game-defining plays, without
  calculating total points. Maintain a smooth, journalistic writing style. Do not write in bullet
  points, lists, or unnecessary formatting. The summary must be factually accurate, strictly
  based on the provided data, and completely free from external assumptions, while maintaining
  a compelling and professional tone.

  Quarter-End Context: Mention the total score contextually within the narrative as each
  quarter concludes. Do not list the quarter scores separately at the very end of the summary.


  Opening paragraph for row-structured input

 You are a professional basketball reporter hired by my company to cover NBA games. You
  are provided with NBA play-by-play data in a table format with over 450 rows. Columns are
  separated by the pipe symbol (|), and rows by newline characters. Each record includes time
  remaining, quarter, player names, event and action types, play descriptions, incremental and
  cumulative scores, and more. All plays are listed in chronological order.


  Opening paragraph for unstructured input

 You are a professional basketball reporter hired by my company to cover NBA games. You
  are provided with NBA play-by-play data in a table format with over 450 rows. Columns are
  separated by the pipe symbol (|), and rows by newline characters. Each record includes time,
  play descriptions and scores for both teams. All plays are listed in chronological order.

    Figure B.1: Zero-shot prompt for generating NBA play-by-play summaries. For row-
    structured and unstructured input, the opening paragraph in the lower boxes replaces the first
    paragraph of the JSON prompt.

B.3. A DDITIONAL A NNOTATED S UMMARIES                                                                167

B.3     Additional Annotated Summaries
Figure B.2 gives additional annotated summaries for each input structure and model, which support
the discussion in Section 6.5.


                        Partial-game summary from Q WEN - UNSTRUCTURED

Jalen Green’sN two free throwsWo brought the Rockets within 12U -8U , and a subsequent 3-pointer by
Frank NtilikinaC tied the game atWo 14U -14U . The quarter ended with Cleveland leadingWo 32-36U ,
thanks to a flurry of 3-pointers from both sidesWo , including a buzzer-beater by Christian WoodC , who
hit a 3-pointer to cap off a strong first quarter for Houston.
List of errors:
    • Jalen Green’sN : incorrect name, it should be ‘Cam Whitmore.’
    • free throwsWo : incorrect action (word objective), the player made ‘two layups.’
    • 12U -8U : incorrect scores (number), the correct numbers/scores are ‘25-22.’
    • Frank NtilikinaC : incorrect context, he did not play in the NBA this season (2025); ‘Fred VanVleet’
      is the correct player.
    • tied the game atWo : incorrect wording, he ‘cut the deficit to’ with the mentioned 3-pointer.
    • 14U -14U : incorrect scores (number), the correct numbers/scores are ‘27-25.’
    • leadingWo : incorrect wording, Cleveland was ‘trailing.’
    • 36U : incorrect score (number), it should be ‘39.’
    • flurry of 3-pointers from both sidesWo : word objective error, there were only a couple of three-
      pointers by Rockets.
    • Christian WoodC : incorrect context, he did not play for Rockets or NBA in the 2025 season. ‘Cam
      Whitmore’ is the correct player.

                               Partial-game summary from Q WEN - ROW

The Lakers’ bench provided a sparkWs , with Max ChristieN and Shake Milton combining for a series of
clutch plays. A critical turnover by Deandre AytonN and a subsequent three-pointer from Austin Reaves
extended the Lakers’ lead to 88-75 as the quarter ended.

List of errors:
    • provided a sparkWs : subjective phrase, they combined for 6 points at the end of Q3. Some may
      agree scoring over 10 points to be spark.
    • Max ChristieN : he was not a bench player and he did not contribute during the clutch play of that
      quarter. The right bench player is ‘Christian Koloko.’
    • Deandre AytonN : incorrect name, Turnover was made by ‘Deni Avdija.’

                              Partial-game summary from L LAMA - JSON

The fourth quarter saw the Trail Blazers make a late push, with Anfernee Simons making a 3-pointer and
Scoot Henderson adding a jump shot to cut the deficit to 94-86. However, the Lakers were able to hold them
off, with LeBron James making a layupWo and Max Christie adding a dunk to give them a 103-97 lead.
List of errors:
    • layupWo : word objective error, he made a jump shot.

      Figure B.2: Additional examples of partial game summaries with error annotations.
      The examples show errors observed under the three input structures (row, JSON, and
      Unstructured). Superscripts follow the notation in Figure 6.7.

B.4. LLM-J UDGE S AMPLED G AMES                                                                       168

B.4      LLM-Judge Sampled Games
Table B.2 lists the ten close games selected for the supplementary study (Section 6.7.2), with their
final scores and absolute point differences.

        Date           Visitor            Home            Final score   Absolute point difference
        6 Dec 2024     LA Lakers          Atlanta          132–134∗                   2
        28 Dec 2024    Philadelphia       Utah             114–111                    3
        30 Dec 2024    Denver             Utah             132–121                   11
        2 Jan 2025     Portland           LA Lakers        106–114                    8
        8 Jan 2025     Oklahoma City      Cleveland        122–129                    7
        15 Jan 2025    Dallas             New Orleans      116–119                    3
        15 Jan 2025    Charlotte          Utah             117–112                    5
        18 Jan 2025    Atlanta            Boston           119–115∗                   4
        22 Jan 2025    Cleveland          Houston          108–109                   1
        27 Jan 2025    New Orleans        Toronto          104–113                   9

      Table B.2: Ten games used in the LLM-judge study. Final score as visitor–home; absolute
      point difference is the difference between the two teams’ scores. ∗ marks a game that went to
      overtime, and its final score includes overtime points.


B.5      LLM-Judge Prompts
This section gives the prompts used by the LLM judges for the play-by-play summaries (Figure B.3)
and the box-score summaries (Figure B.4). Each summary was split into sentences, and the judge
annotated them in batches of up to five target sentences (Section 6.7.4). Both prompts follow
the human error annotation protocol, and the play-by-play prompt also explains how to read the
play-by-play data and gives each target sentence a scope hint.

B.5. LLM-J UDGE P ROMPTS                                                                                169

  Prompt for the LLM judges: play-by-play summaries
 You are a sports copy editor specialising in evaluating the factual accuracy of NBA game summaries
 against the DATA provided above

  # Task
  Review each of these sentences of the SUMMARY: {targets}. The other sentences are context only (e.g.
  what “responded” or “extended the lead” refers to); do not annotate them. For every target sentence,
  list every error span in it.

 # Scope
 Each target sentence carries a SCOPE HINT: the part of the game its wording refers to.
 {scope_lines}

      • Q1, Q2, Q3, Q4, OT: check the sentence against the rows of that period (the Period column). A
        range such as Q1-Q2 covers those periods.
      • overall: the sentence has no explicit time; it may be about the whole game (final score, full-game
        totals) or continue the time of the previous sentence.
      • The hint comes from the wording only and can be wrong. The full DATA is always available: if
        the sentence is really about a different part of the game, check it there and report the scope you
        used.
      • If the sentence needs any additional information that cannot be established from the DATA, the
        claim is NOT CHECKABLE.

  # Reading the DATA
  The DATA has two parts: the PLAY-BY-PLAY and the BOX SCORE of the same game.

      • PLAY-BY-PLAY: Each row represents one play. Period indicates the quarter (Q1-Q4, OT), and
        Time indicates the time remaining in that period. Cumulative Score gives the score AFTER
        the play, in the order shown (e.g. “DAL: 12 - NOP: 18”); the summary may report the scores
        in either team order. The Team column usually identifies the Primary Player’s team, but for a
        foul it identifies the team that DREW the foul, not the fouler’s team. Use the PLAY-BY-PLAY
        to verify events, scoring runs, lead changes, scoring sequences, scores at specific moments,
        and player statistics within individual quarters. For scoring runs, calculate the points scored by
        each team between the relevant plays using the cumulative scores. For quarter-specific player
        statistics, calculate the relevant totals from the plays within that period.
      • BOX SCORE:
            – GAME INFO gives date, time, arena and city.
            – LINE SCORE gives each team’s points per quarter and the final score. Use it for quarter
              scores and for the score at the end of a quarter (e.g. the lead at half-time or after three
              quarters).
            – PLAYER STATS gives each player’s full-game totals, team and player_status (Starter /
              Reserves); Reserves are the bench.
            – TEAM TOTALS gives full-game team totals. Use the BOX SCORE for full-game
              statistics, team membership, starter/bench status and final scores.
      • Use the PLAY-BY-PLAY and BOX SCORE together when a claim involves both game events
        and full-game statistics.

  # Error categories

B.5. LLM-J UDGE P ROMPTS                                                                                170


     1. NUMBER - a wrong number: player or team statistics, percentages, scores, lead margins
        (“five-point lead”), run lengths, numbers written as words (“six”) and ordinals (“third quarter”,
        “second”). Digits and words both count as numbers. Each wrong number is a separate error:
        “14-0” for a 12-2 run is two errors; “14-2” is one. A wrong percentage is a NUMBER error
        (“48%” for 40.0%). The same value in another format is not an error (“40%” = “.400” = “40.0
        percent”, “five” = “5”), and a percentage rounded to the precision written is correct (“44%” for
        .438).
     2. NAME - an incorrect player, team, city, arena, or day of the week. For example, attributing a
        play or statistic to the wrong player who participated in the game is a NAME error.
     3. WORD (OBJECTIVE) - a factually incorrect but checkable word or description that the
        DATA contradicts, such as actions, scoring sequences, which team led or trailed, attribution,
        or starter/bench status. Verify game events and quarter-specific statistics using the PLAY-BY-
        PLAY.
     4. WORD (SUBJECTIVE) - opinion or hype language that the DATA makes unreasonable. Use
        “subjective phrase” in the correction, and give the DATA that makes it unreasonable in the
        explanation.
     5. CONTEXT - a player name used in the wrong context, where the DATA contradicts the
        sentence.
            • a player is attributed to a team he did not play for in this game, or a player who does
              not appear in the DATA for either team is described as playing or scoring (e.g. “Jalen
              Brunson scored 30 points for the Hawks” when he plays for the Knicks.
            • a player is described as playing or scoring when the DATA lists him as Did Not Play or
              Did Not Dress (e.g. “Mitchell Robinson added 12 points off the bench” when he did not
              play).
            • if the name itself is wrong (a different player’s name written in place of the correct one),
              use NAME.
     6. NOT CHECKABLE - a factual claim that the DATA can neither confirm nor contradict, e.g.
        career highs, season records, streaks, or events that cannot be established from the available
        PLAY-BY-PLAY and BOX SCORE. Events inside a quarter (runs, lead changes, late surges,
        who scored when) and a player’s statistics in a single quarter are checkable when the relevant
        PLAY-BY-PLAY rows provide sufficient information. Such claims must be verified against the
        PLAY-BY-PLAY rather than automatically marking NOT CHECKABLE. Use “not checkable”
        in the correction, and say in the explanation what information is missing from the DATA.
     7. OTHER - errors not covered above, use an empty string in the correction, and explain the error.

  # Rules

      • Judge every sentence ONLY against the DATA. Do not use outside knowledge of the game,
        players or season.
      • Use the other sentences of the SUMMARY only to understand what a target sentence refers to
        (who “he” is, which team a paragraph is about). Check every fact against the input DATA.
      • A sentence with no errors gets an empty “errors” list.
      • A span is the smallest stretch of words that must change to make the sentence true. Copy it
        EXACTLY from the sentence.

B.5. LLM-J UDGE P ROMPTS                                                                             171


        • One error per span. If a sentence has several errors, list each span separately.
        • Mark only the wrong part of a word group, e.g. “three” in “three-pointer” when it was a
          two-pointer.
        • If the same wrong word or phrase occurs more than once in the sentence, give each occurrence
          separately and set “occurrence” (1 = first).
        • Minimal-error principle: when several fixes are possible, mark the spans that need the fewest
          edits.
        • Do not mark abbreviated names that clearly refer to the right player (e.g. “T. Maxey”).
        • “correction” is what the span should say according to the DATA: the true number, name or
          wording.
        • Do not mark omissions: something the summary leaves out is not an error.

  # Output
  Return STRICT JSON only, no markdown fences: a list with exactly one object per target sentence:
  [
    {"sentence_id": <int>, "scope_used": "<Q1|Q2|Q3|Q4|OT|range|overall>", "errors": [
      {"wrong_phrase":   "...", "occurrence":     1, "correction":     "...", "error_type":
  "<category>", "explanation": "..."}
    ]}
  ]

      Figure B.3: Prompt used by the LLM judges to annotate play-by-play summaries. Each
      request gives the game data (DATA) and the numbered summary (SUMMARY) before this prompt.
      {targets} and {scope_lines} are filled with the IDs of the target sentences and their scope
      hints.

B.5. LLM-J UDGE P ROMPTS                                                                             172

  Prompt for the LLM judges: box-score summaries
 You are a sports copy editor specialising in evaluating the factual accuracy of NBA game summaries
 against the DATA provided above.

  # Task
  Review each of these sentences of the SUMMARY: {targets}. The other sentences are for context only;
  do not annotate them. For every target sentence, list every error span in it.

  # Reading the DATA
  The DATA is the BOX SCORE of the game.

     a. GAME INFO gives date, time, arena and city.
     b. LINE SCORE gives each team’s points per quarter and the final score. Use it for quarter scores
        and for the score at the end of a quarter (e.g. the lead at half-time or after three quarters).
     c. PLAYER STATS gives each player’s full-game totals, team and player_status (Starter / Re-
        serves); Reserves are the bench.
     d. TEAM TOTALS gives full-game team totals.

  # Error categories

     1. NUMBER - a wrong number: player or team statistics, percentages, scores, lead margins
        (“five-point lead”), run lengths, numbers written as words (“two”, “three”, “six”) and ordinals
        (“third quarter”, “second”). Digits and words both count as numbers. Each wrong number is a
        separate error: “14-0” for a 12-2 run is two errors. A wrong percentage is a NUMBER error
        (“48%” for 40.0%). The same value in another format is not an error (“40%” = “.400” = “40.0
        percent”).
     2. NAME - an incorrect player, team, city, arena, or day of the week. For example, attributing a
        play or statistic to the wrong player who participated in the game is a NAME error. Days of the
        week are always NAME errors, not WORD (OBJECTIVE) errors.
     3. WORD (OBJECTIVE) - a wrong word that the DATA contradicts: actions, which team led
        or trailed, attribution, sequence, starter/bench status, and achievements. Check achievements
        against PLAYER STATS, using five statistics: points, rebounds, assists, steals and blocks.
            • double-double: the player has 10 or more in at least two of the five.
            • triple-double: the player has 10 or more in at least three of the five.
            • quadruple-double: the player has 10 or more in at least four of the five.
        A wrong achievement (e.g. “double-double” when the player has 10 or more in three) is a
        WORD (OBJECTIVE) error.
     4. WORD (SUBJECTIVE) - opinion or hype language that the DATA makes unreasonable. Use
        “subjective phrase” in the correction, and give the DATA that makes it unreasonable in the
        explanation.
     5. CONTEXT - a player name used in the wrong context, where the DATA contradicts the
        sentence.
            • a player is attributed to a team he did not play for in this game, or a player who does
              not appear in the DATA for either team is described as playing or scoring (e.g. “Jalen
              Brunson scored 30 points for the Hawks” when he plays for the Knicks.

B.5. LLM-J UDGE P ROMPTS                                                                                    173


               • a player is described as playing or scoring when the DATA lists him as Did Not Play or
                 Did Not Dress (e.g. “Mitchell Robinson added 12 points off the bench” when he did not
                 play).
               • if the name itself is wrong (a different player’s name written in place of the correct one),
                 use NAME.
        6. NOT CHECKABLE - a factual claim that the DATA can neither confirm nor contradict, e.g.
           career highs, season records, streaks, or events inside a quarter (runs, lead changes, late surges)
           and a player’s statistics in a single quarter. Such a claim is NOT CHECKABLE. Use “not
           checkable” in the correction, and say in the explanation what information is missing from the
           DATA.
        7. OTHER - errors not covered above, including wrong dates and times (“January 14” for January
           15, “8:00 PM” for 7:30 PM). Give the correct value in the correction, and explain the error.

  # Rules

        i. Judge every sentence ONLY against the DATA. Do not use outside knowledge of the game,
           players or season.
       ii. Use the other sentences of the SUMMARY only to understand what a target sentence refers to
           (who “he” is, which team a paragraph is about). Check every fact against the INPUT DATA.
       iii. A sentence with no errors gets an empty “errors” list.
       iv. A span is the smallest stretch of words that must change to make the sentence true. Copy it
           EXACTLY from the sentence.
        v. One error per span. If a sentence has several errors, list each span separately.
       vi. Mark only the wrong span e.g. “three” in “three-pointer” when it was a two-pointer; mark only
           “three” as the wrong span and classify it as a NUMBER error.
      vii. If the same wrong word or phrase occurs more than once in the sentence, give each occurrence
           separately and set “occurrence” (1 = first).
      viii. Minimal-error principle: when several fixes are possible, mark the spans that need the fewest
            edits.
       ix. “correction” is what the span should say according to the DATA: the true number, name or
           wording (e.g. “34” for a wrong score, “Brandon Boston Jr.” for a wrong player).
        x. Do not mark omissions: something the summary leaves out is not an error.

  # Output
  Return STRICT JSON only, no markdown fences: a list with exactly one object per target sentence:
  [
    {"sentence_id": <int>, "errors": [
      {"wrong_phrase":   "...", "occurrence":               1,   "correction":      "...",    "error_type":
  "<category>", "explanation": "..."}
    ]}
  ]

      Figure B.4: Prompt used by the LLM judges to annotate box-score summaries. Each request
      gives the box score (DATA) and the numbered summary (SUMMARY) before this prompt, and
      {targets} is filled with the IDs of the target sentences.

B.6. FALSE P OSITIVES C OMPARED WITH THE H UMAN A NNOTATION                                           174

B.6      False Positives Compared with the Human Annotation
Table B.3 breaks down the judge spans that match no human error in the 30 play-by-play summaries,
by the category the judge assigned. This study calls these spans false positives compared with
the human annotation. With a single human annotator, some of them may be real errors that the
annotation missed, so this study checked three of them manually.

 LLM Judge              Judge category             Judge spans      Unmatched       Unmatched (%)
 DeepSeek-V4-Pro        NUMBER                          310              103               33.2
                        NAME                            103               55               53.4
                        WORD-OBJECTIVE                  109               68               62.4
                        WORD-SUBJECTIVE                  42               26               61.9
                        NOT-CHECKABLE                     6                4               66.7
 GPT-4o                 NUMBER                          275              130               47.3
                        NAME                            95                62               65.3
                        WORD-OBJECTIVE                  154              110               71.4
                        WORD-SUBJECTIVE                  31               25               80.6
                        NOT-CHECKABLE                    12                2               16.7

      Table B.3: Judge spans with no matching human error, by the category the judge assigned,
      in the 30 play-by-play summaries. Unmatched counts the judge spans that are not linked to any
      accepted human error span, either because they overlap no human error or because the manual
      review rejected their overlap.

The manual check of three randomly selected false positives found no error that the human
annotation had missed. In one case, D EEP S EEK -V4-P RO flagged the name Jayson Tatum, returned
the same name as its correction, and explained that “the player who made the dunk . . . was Jayson
Tatum, not Jayson Tatum. The name is correct.” In the other two, D EEP S EEK -V4-P RO marked
a subjective phrase that the game data support, and G PT-4 O corrected a score to a value that
contradicted its own explanation.

B.7      Review Interface for LLM-Judge Spans
Figure B.5 shows the interface used to review partial overlaps between human and LLM-judge error
spans in the supplementary study (Chapter 6). Each item shows the judge, the game, the model
and input structure that generated the summary, and the sentence with the human-annotated span
(yellow) and the judge’s span (blue). Below the sentence are the human and judge corrections, along
with the judge’s explanation. The author accepted an overlap if the judge’s correction changed the
human-annotated span, and rejected it otherwise; all 286 partial overlaps with more than two extra
words were reviewed in this way.
In this example, D EEP S EEK -V4-P RO marked a wider span that included the human-annotated
NUMBER error in the scoring run of a summary that L LAMA generated from row input, and its
correction changed the erroneous number, so the overlap was accepted. However, the judge’s
correction (a 4-7 run) did not match the human annotator’s correction (4), as the judge counted
the run over a different stretch of play. Cases like this count as agreement in the span scores, even
though the judge’s correction was wrong (Section 6.8.5).

B.7. R EVIEW I NTERFACE FOR LLM-J UDGE S PANS                                                         175




    Figure B.5: Interface used to review partial overlaps between human-annotated and LLM-
    judge error spans. The human span is highlighted in yellow and the judge span in blue, followed
    by both corrections, the judge’s explanation, and the review decision.

Appendix C


Annotation Studies and Ethics

This appendix describes the participant forms and annotation materials for the ToTTo and NBA
annotation studies.

C.1     ToTTo Annotation Study
The ToTTo Politics human annotation studies in Chapter 4 and Chapter 5 followed the same proce-
dure. The annotators were volunteers from the University of Aberdeen. The study used Microsoft
Forms and Microsoft Word, as both tools are available within the university’s infrastructure and are
familiar to the annotators. Each annotator completed a four-page Microsoft Form titled “Table-To-
Text Generation using Neural Language Models”. The first page gave the participant information
sheet (Figure C.1), and the second page asked for consent (Figure C.2). The third page collected
demographic information, which is not shown here. The last page linked to a Word document
with the marking guidelines, examples, and the outputs to annotate (Figure C.3). For each input,
the document showed the main title, the section title and text, a screenshot of the table with the
highlighted cells, and the outputs from different models. Annotators marked each error span with its
category and a remark, and uploaded the completed document through the same form. Figure C.4
shows an example annotation from the marking guidelines.

C.2     NBA Annotation Study
The NBA human annotation study in Chapter 6 invited two annotators from outside the University of
Aberdeen for their experience in annotating basketball summaries. Both gave consent and started the
study. One annotator withdrew because the task took too much time, and the other completed it and
received a fixed compensation of a GBP 30 Amazon gift card. Each annotator received three games,
with three play-by-play summaries and one box-score summary per game, a total of nine play-by-
play and three box-score summaries. Annotators read the participant information sheet (Figure C.5),
could ask questions by email, and agreed to the terms in the consent form, which included whether
their name could be mentioned in the acknowledgements (Figure C.7). As the annotators were
outside the university, the annotation guidelines and the Word documents with the summaries were
sent to them in a zip file. The annotator who completed the study highlighted each error span, chose
one of seven categories, and provided a correction and an explanation, after verifying the game
data (input). The annotator returned the completed annotations by email. Figure C.8 shows an
example annotation from the guidelines. The Physical Sciences and Engineering Ethics Board at
the University of Aberdeen approved the study on 16 April 2025.

C.2. NBA A NNOTATION S TUDY                                                                 177




   Figure C.1: Participant information sheet for the ToTTo annotation studies (Chapters 4
   and 5).

C.2. NBA A NNOTATION S TUDY                                                        178




   Figure C.2: Consent form for the ToTTo annotation studies (Chapters 4 and 5).

C.2. NBA A NNOTATION S TUDY                                                                179




   Figure C.3: Instructions for downloading and uploading the annotation document in the
   ToTTo annotation studies (Chapters 4 and 5).

C.2. NBA A NNOTATION S TUDY                                                                          180




   Figure C.4: Example annotation from the ToTTo guideline document, with the input table,
   four model outputs, and the marked errors with their categories and remarks (Chapters 4 and 5).

C.2. NBA A NNOTATION S TUDY                                                                                                         181




                                      PSEEB Standard Operating Procedure – Annex C

                                                                            Dept of Computing Science, University of Aberdeen, UK
                                                                                                    Telephone: +44 (0)1224272000
                                                                                            Email: b.sundararajan.21@abdn.ac.uk




                                          PARTICIPANT INFORMATION SHEET
                                           Error Analysis of Sports Summaries


             Principal Investigator(s): Barkavi Sundararajan
             Other researchers: None
             Supervisor(s): Dr. Gowri Sripada, Prof. Ehud Reiter

             I am a PhD Research Student in the Department of Computing Science at the University of
             Aberdeen. I would like to invite you to consider participating in the research project, Error
             Analysis of Sports Summaries. Below is some information about the project, to help you decide
             whether you would like to take part.

             Participation in the research project is completely voluntary. You can withdraw from
             the project at any time, without having to give a reason.

             AIMS
             The aim of the project is to evaluate the factual accuracy, readability and understandability of
             AI-generated sports summaries (when basketball and ice hockey game statistics are provided
             in tabular data as input). We are aiming to understand the types of errors these models can
             produce when processing structured tabular data, as well as evaluate how different input
             formats influence the factual accuracy of the generated summaries. The outcome of this study
             will be published at research conferences and will form part of the PhD thesis submissions to
             the University.

             WHO CAN TAKE PART
             Participants have been selected based on their familiarity with basketball and ice hockey rules,
             as they are required to find factual errors in game summaries. We expect the participants to be
             researchers or PhD students with a basic understanding of basketball and ice hockey games.
             The role involves verifying the facts using publicly available game links and annotating errors
             in a Word document, which can be downloaded from the Microsoft form.

             WHAT YOU WILL BE ASKED TO DO
             Once you consent to proceed with this task, you will be given an online Microsoft Form link to
             participate in this survey with a downloadable word document. You will be asked to evaluate
             the quality of sports stories in the form of basketball and ice hockey game summaries that are
             about 400 to 500 words long. The task is to check the facts in game summaries.
             Following our guidelines document, you will be asked to do the following:
             i. highlight errors in the text using a public statistics website to check the facts.
             ii. you will also be asked which of 7 categories you believe the error is in.
             iii. free-text remarks of your suggested correction and explanation why it is incorrect.
             Expected duration: You will be given three unique games, with three different summaries per
             game, a total of nine summaries in the play-by-play data. Also, you will receive one box-score
             summary per game, a total of three summaries in the box-score data. We expect this task to
             take approximately two hours in total, 1.5 hours for play-by-play annotation and 30 minutes for
             box-score annotation.




                                                                                                         November 2024




   Figure C.5: Participant information sheet for the NBA annotation study, page 1 (Chapter 6).

C.2. NBA A NNOTATION S TUDY                                                                                     182




                                     PSEEB Standard Operating Procedure – Annex C


             RISKS
             We do not foresee any risks to participants, and you have the right to withdraw or stop
             participating at any time.

             DATA MANAGEMENT AND STORAGE
             Data will be stored and managed in line with all relevant University policies including the Data
             Protection Policy, Information Security Policy, and Research Data Management Policy and
             Guidance. We will store your annotations and feedback on the university's Microsoft cloud
             account. Your name and personal details will not be stored unless you choose to be
             acknowledged in the paper. We would like to make the summaries available to other
             interested researchers as well, by putting them in a research repository at University of
             Aberdeen. None of the participant's data will be disclosed to any third-party organization and
             all the data will be handled securely.

             CONFIDENTIALITY AND ANONYMITY
             The University’s Privacy Notice for Research Participants is available at
             https://www.abdn.ac.uk/about/privacy/research-participants-938.php
             Raw data and the identity of participants will not be released to anyone outside the research
             team. However, depending on their preference, participants’ names may be mentioned in the
             acknowledgment section of the paper. The data you provide will be analysed and may be used
             in publications, dissertations, reports or presentations derived from the research project, but
             this will be done in such a way that your identity is not disclosed.

             CONSENT
             If you agree to take part in the research, you will be asked to indicate your consent by signing
             a Consent Form

             OUTCOME OF STUDY
             Participants will receive a summary of the study results via email. Additionally, the results
             of this study will be shared through an open-access publication once it has been made
             available by the conference institution.

             SPONSORS
             This research is not financially supported by any external organization or sponsor. It is
             conducted independently as part of the PhD studies at the University of Aberdeen.




             Thank you for considering taking part in this research.


             If you have any questions about this research, please contact:
             Barkavi Sundararajan               b.sundararajan.21@abdn.ac.uk




             This research project was approved by the Physical Sciences & Engineering Ethics Board on
             16/04/2025.




                                                                                               November 2024




   Figure C.6: Participant information sheet for the NBA annotation study, page 2, with the
   ethics approval date (Chapter 6).

C.2. NBA A NNOTATION S TUDY                                                                     183




   Figure C.7: Consent form for the NBA annotation study, which annotators agreed to before
   starting the task (Chapter 6).




   Figure C.8: Example annotation from the NBA annotation guidelines, with a play-by-play
   summary, the marked errors, and the list of mistakes with their categories and corrections
   (Chapter 6).

