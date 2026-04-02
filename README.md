# JOPR: Joint Optimization with Universal Phone Recognition Improves Mandarin-English Code-Switching Speech Recognition

By Cao Hong Nga, Nghi C. Tran, Jia-Ching Wang,
## Overview
We implement Joint Optimization with Universal Phone Recognition (JOPR) on SEAME Mandarin-English Code-switching Speech Corpus that is available at https://catalog.ldc.upenn.edu/LDC2015S04abstract

The figure below shows JOPR approach.
<p align="center">
  <img width="300" alt="fig_method" src="figs/abstract.png">
</p>


### Training
- Training multilingual acoustic model using config/train_asr_transformer.yaml configuration file.
- Training language model using config/train_lm_transformer.yaml configuration file.
- Training JOPR using config/train_asr_transformer_mto.yaml configuration file.
- data folder contains tokens list for training the models.

### Dataset
For unlabeled data, we utilize part IV of the National Speech Corpus (NSC). The corpus is available at https://www.imda.gov.sg/programme-listing/digital-services-lab/national-speech-corpus.

For labeled data, we use SEAME Mandarin-English Code-switching Speech Corpus The corpus is available at https://catalog.ldc.upenn.edu/LDC2015S04.






