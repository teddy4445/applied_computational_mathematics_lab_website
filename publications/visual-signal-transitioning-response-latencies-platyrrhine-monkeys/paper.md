## Introduction

We evaluated the prevalence of visual signaling transitions and the response latency occurring during these transitions in captive group of two understudied species of platyrrhine monkeys: white-faced saki monkeys (*Pithecia pithecia*) and white-fronted marmosets (*Callithrix geoffryi)*.

## Methods

### Ethical Note

Our study was reviewed and approved by the Little Rock Zoo’s Animal Care and Use Committee and adhered to the American Society of Primatologists (ASP) Principles for the Ethical Treatment of Non-Human Primates as well as the Animal Behavior Society’s (ABS) Guidelines for the Treatment of Animals in Behavioral Research and Teaching.

### Data Collection

We collected data at Little Rock Zoo through video recordings using opportunistic sampling, focusing on recording only communicative interactions that occurred among the monkeys. We collected data for four white-faced saki monkeys (2 pairs, housed separately from each other) and three white-fronted marmosets (one pair with their offspring, housed with one of the two white-faced saki monkey pairs) using non-invasive techniques by filming in typical visitor areas during peak activity hours (9:00–13:00). Over 153 visiting hours, we recorded 20.65 hours of video footage that clearly featured communicative bouts and associated visual signaling behaviors. Additional details regarding data collection procedures can be found in the electronic supplement.

### Data Coding

We used a custom annotation template in ELAN 6.5, consistent with previous studies, to review and code video footage. First, we identified the onset, duration, and offset of all intraspecific communicative bouts, defined as the exchange of one or more visual signals between monkeys of the same species, occurring within a distinct socio-environmental context and its related circumstances (e.g., two monkeys exchanging visual signals during a dispute over a highly prized food item). These visual signals represent mechanically ineffective and visible actions of the face (facial signals) or body (manual signals) produced by monkeys during social interactions with conspecifics. Our coding of facial and manual signals was also guided by established communicative ethograms (see electronic supplement). We focus exclusively on visual signals that are directed towards conspecifics (i.e., the signaler’s gaze is fixated on the recipient, and both their head and body are oriented towards them). We excluded all signals not clearly directed towards a conspecific (or that were directed towards a different species) from analysis. Second, we documented the identities of both the signaler and recipient, along with their respective species. We evaluated visual signal types for interobserver reliability, with a high level of agreement (k = 0.947). Additional information for all data coding procedures can be found in the electronic supplement).

### Data Analysis

For each communicative bout, we identified instances of visual signaling transitions, or instances when one monkey (A) directed a visual signal toward a conspecific (B), and within the same communicative bout, monkey B then directed a visual signal back to monkey A (in other words, A → B then B → A). We combined visual signaling transitions into a single data point to facilitate comparisons among species. By “directing” a signal, we mean that the monkey is fixating its gaze on, and has its body positioned towards, the other monkey. After identifying all instances of visual signal transitioning, we then recorded the response latency of the transitions, which is the amount of time (ms) that elapsed between the offset of signaling exchange A → B to the onset of signaling exchange B → A. A response latency value of zero indicates that B → A occurred during the production of A → B (i.e., signaling overlap occurred), whereas a nonzero value for response latency indicates a pause (or no signaling overlap) between A → B and B → A. We used a Generalized Linear Mixed Model (GLMM) to assess whether species type had a significant impact on response latencies, with dyad identity set as a random intercept (to account for idiosyncratic differences in behavior). We evaluated this model against a null counterpart, which had no fixed effects, using the ANOVA function in R assess fit. Finally, we assessed our full model for homoscedasticity using the Levene test.

## Results

Our final dataset included 383 communicative interactions and 827 visual signals (*N* = 77 facial signals, *N* = 750 manual signals). Of the 827 visual signals observed, 627 were produced by white-faced saki monkeys, while 200 came from white-fronted marmosets. Of the 383 communicative bouts, 75 included one (or more) bouts of visual signal transitioning (with 148 transitions observed). Our GLMM did not demonstrate a significantly better fit than our null model (χ<sup>2</sup>(1) = 2.042, *p* = 0.153), indicating no statistically significant differences in response latencies by species. The homoscedasticity assumption was satisfied in our full model (F = 2.038, *p* = 0.156). However, of the 148 visual signaling transitions observed, 135 were associated with communicative bouts between white-faced saki monkeys.

Of the 148 visual signaling transitions, 99 were associated with pauses (indicated by a nonzero latency time) ranging from 6 ms to 82,545 ms. The mean latency across all pauses was 8681 ± SD 14218 ms (Fig. 1).

## Discussion

We found that visual signaling transitions were rarely observed in the platyrrhine monkeys and that response latencies were highly variable within these visual signal transitions. Consistent with the literature on chimpanzees and bonobos, we found that overlapping responses do frequently occur during visual signaling transitions (Fröhlich *et al*., 2016; Kolff & Pika, 2025). However, when a pause (i.e., no signaling overlap) is present, it is typically much longer on average than what has been reported with great apes, such as chimpanzees and humans (Fröhlich *et al*., 2016; Kolff & Pika, 2025). These results may indicate that signal-signal transitions and pauses are not characteristic of this captive group of platyrrhine monkeys, unlike in great apes. However, further research involving larger populations of different platyrrhine monkey individuals and species (both captive and wild) is needed to validate these findings. Additionally, future studies should integrate additional modes of communication into their analyses (such as vocalizations) and investigate how multimodal communication influences signaling transitions and response latencies. It is also essential to investigate transitions between action-signals and signal-actions (Kolff & Pika, 2025; Tibesar *et al*., 2026).

<figure id="fig-1">
<img src="figures/fig-1.webp" width="546" height="404" alt="Latency times (in milliseconds) related to visual signaling transitions that included pauses in white-faced saki monkeys (Pithecia pithecia) and white-fronted marmosets (Callithrix geoffroyi) housed a" loading="lazy" decoding="async">
<figcaption><strong>Fig. 1</strong> Latency times (in milliseconds) related to visual signaling transitions that included pauses in white-faced saki monkeys (Pithecia pithecia) and white-fronted marmosets (Callithrix geoffroyi) housed at the Little Rock Zoo in Arkansas, U.S.A., in 2023. Solid black dots represent the mean latency values for each species, while the black lines indicate the standard deviation.</figcaption>
</figure>

**Supplementary Information** The online version contains supplementary material available at https://doi.org/10.1007/s10764-026-00581-y.

**Data availability** All data generated or analyzed during this study are included in this published article’s electronic supplement.

### Declarations

**Conflict of interest** The authors declare that they have no conflict of interest.

## References

- Cosper, S. H., & Pika, S. (2025). Human turn-taking development: A multi-faceted review of turn-taking comprehension and production in the first years of life. Psychonomic Bulletin & Review, 32(6), 2669–2695. [doi:10.3758/s13423-025-02749-8](https://doi.org/10.3758/s13423-025-02749-8)
- Fröhlich, M., Kuchenbuch, P., Müller, G., Fruth, B., Furuichi, T., Wittig, R. M., & Pika, S. (2016). Unpeeling the layers of language: Bonobos and chimpanzees engage in cooperative turn-taking sequences. Scientific Reports, 6(1), Article 25887. [doi:10.1038/srep25887](https://doi.org/10.1038/srep25887)
- Kolff, K., & Pika, S. (2025). Turn-taking in grooming interactions of chimpanzees (Pan troglodytes schweinfurthii) in the wild: The role of demographic and social factors. Animal Cognition, 28(1), 26. [doi:10.1007/s10071-025-01940-7](https://doi.org/10.1007/s10071-025-01940-7)
- Tibesar, P., Crockford, C., Le Floch, A., & Pika, S. (2026). Turn-taking in grooming interactions of sooty mangabeys (Cercocebus atys) in the wild. Animal Cognition, 29(1), Article 40. [doi:10.1007/s10071-025-02040-2](https://doi.org/10.1007/s10071-025-02040-2)
- van Boekholt, B., Kolff, K., Vlaeyen, J. M. R., Abreu, F., Southern, L. M., Tibesar, P., & Pika, S. (2026). Turn-taking beyond humans: Insights from nonhuman animals. In H. Nesi & P. Milin (Eds.), International encyclopedia of language and linguistics, third edition (pp. 116–119). Elsevier. [doi:10.1016/B978-0-323-95504-1.00562-7](https://doi.org/10.1016/B978-0-323-95504-1.00562-7)
