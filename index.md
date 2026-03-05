# Personalized Electrolaryngeal Voice Conversion with a Single Pre-operative Utterance

## Abstact

Electrolaryngeal voice conversion (ELVC) enhances the mechanical speech of laryngectomees to improve naturalness and intelligibility. While personalized ELVC typically requires extensive pre-operative recordings for supervised training, this paper investigates a one-shot scenario where only one natural utterance is available for timbre preservation. We evaluate two strategies using zero-shot VC models: (1) a cascaded approach, performing ELVC followed by secondary conversion to the target timbre; and (2) a pseudo-target strategy, using a zero-shot model to generate synthetic training data for a supervised ELVC model. Results indicate that the cascaded approach outperforms the pseudo-target strategy, remarkably improving speaker similarity and quality with minimal impact on intelligibility. We also demonstrate that direct application of zero-shot models to ELVC fails due to domain mismatch, confirming the necessity of our proposed framework for one-shot personalized voice restoration.

## VC Approaches

* LLE[^first]: Locally Linear Embedding with the following features and their usage:
    - Weight estimation and reconstruction: 
        1. For Cascade (Waveform) and Pseudo-Target Strategy: features extracted from the 6th layer of WavLM Large
        2. For Cascade (Feature) and Refined Cascade (Feature): features extracted from either WavLM-Large, HuBERT, or Whisper-small
    - Neighbor search and alignment: Chinese-HuBERT Large
* Seed-VC[^second]: : Seed-VC v1, a zero-shot diffusion-based VC model
* FreeVC[^third]: A High-quality, text-free, one-shot VC model
* Vevo[^fourth]: A zero-shot VC framework that decouples style, timbre, and linguistic content (we used only the flow-matching transformer component)
* ELXX/BYELXX: EL speaker id
* NLXX/BNLXX: NL speakers id (Male: NL01, NL08, BNL02; Female: NL06)

## Illustration of the implemented one-shot personalized ELVC frameworks and refinement

### The Pseudo-target Strategy
![flowchart](figures\pseudo_target_flowchart.png)

### The Cascade Approach
![flowchart](figures\cascade_flowchart.png)

### Supervised Refinement of the Feature-level Cascade Approach
![flowchart](figures\fine_tune_flowchart.png)

## Objective evaluation

Fow Quality:
* SpeechBERTScore: objective metric for measuring semantic fidelity
* UTMOS: objective metric for predicted perceptual quality

For speech intelligibility:
* SER: syllable error rate of a given speech calculated using a self-trained syllable recognition system

For speaker similarity:
* Similarity: cosine similarity between the converted and reference utterances, calculated with a resemblyzer in the Amphion toolkit


### Table 1: Average performance across four speaker pairs. SER indicates Syllable Error Rate (%). Lower SER is better; higher values are better for other metrics.

![table_1](figures/personalized_ELVC_table_1.png)

### Table 2: Subjective evaluation results for S1 vs S2. MOS scores are reported as 95% confidence interval. Win/Same rate show the percentages for listener choices in the ABX test.

![table_2](figures/personalized_ELVC_table_2.png)


## Audio samples

### Category: 

* source speech: speech from EL01, BYEL02, EL08, EL06
* target speech: speech from NL01, BNL02, NL08, NL06
* For the tables below, the rows are the systems implemented, and the columns are the target speakers used for conversion.

**sample 1**

* transcription: 他捐了很多衣物給災區 (ta juan le hen duo yi wu gei zai qu)

| Category |   System  |        NL01        |        BNL02         |         NL08        |        NL06         |
|:---------:|:------------------:|:-------------------:|:-------------------:|:-------------------:|:-------------------:|
| Input | EL (Unprocessed) | <audio src="audio/EL_baselines/EL01v4/EL01v4_281.wav" controls preload></audio> | <audio src="audio/EL_baselines/BYEL02/BYEL02_281.wav" controls preload></audio> | <audio src="audio/EL_baselines/EL08v4/EL08v4_281.wav" controls preload></audio> | <audio src="audio/EL_baselines/EL06v4/EL06v4_281.wav" controls preload></audio> |
| Input | Target speech | <audio src="audio/NL_target/NL01v4/NL01v4_281.wav" controls preload></audio> | <audio src="audio/NL_target/BNL02/BNL02_281.wav" controls preload></audio> | <audio src="audio/NL_target/NL08v4/NL08v4_281.wav" controls preload></audio> | <audio src="audio/NL_target/NL06v4/NL06v4_281.wav" controls preload></audio> |
|===========|====================|====================|====================|====================|====================|
| Baselines |  Supervised ELVC  | <audio src="audio/EL01-NL01/LLE_cnhu_EL01-NL01/LLE_cnhu_EL01-NL01_281.wav" controls preload></audio> | <audio src="audio/BYEL02-BNL02/LLE_BYEL02-BNL02_cnhu/LLE_BYEL02-BNL02_cnhu_281.wav" controls preload></audio> | <audio src="audio/EL08-NL08/LLE_EL08-NL08_cnhu/LLE_EL08-NL08_cnhu_281.wav" controls preload></audio> | <audio src="audio/EL06-NL06/LLE_EL06_NL06_cnhu/LLE_EL06_NL06_cnhu_281.wav" controls preload></audio> |
| Baselines |  Direct Zero-Shot (Seed-VC)   | <audio src="audio/EL01-NL01/seedvc_EL01-NL01/seedvc_EL01-NL01_281.wav" controls preload></audio> | <audio src="audio/BYEL02-BNL02/seedvc_BYEL02-BNL02/seedvc_BYEL02-BNL02_281.wav" controls preload></audio> |<audio src="audio/EL08-NL08/seedvc_EL08-NL08/seedvc_EL08-NL08_281.wav" controls preload></audio> | <audio src="audio/EL06-NL06/seedvc_EL06-NL06/seedvc_EL06-NL06_281.wav" controls preload></audio> |
| Baselines |  Direct Zero-Shot (Vevo)    | <audio src="audio/EL01-NL01/vevotimbre_EL01-NL01/vevotimbre_EL01-NL01_281.wav" controls preload></audio> | <audio src="audio/BYEL02-BNL02/vevotimbre_BYEL02-BNL02/vevotimbre_BYEL02-BNL02_281.wav" controls preload></audio> | <audio src="audio/EL08-NL08/vevotimbre_EL08-NL08/vevotimbre_EL08-NL08_281.wav" controls preload></audio> | <audio src="audio/EL06-NL06/vevotimbre_EL06-NL06/vevotimbre_EL06-NL06_281.wav" controls preload></audio> |
| Baselines |  Direct Zero-Shot (FreeVC)   | <audio src="audio/EL01-NL01/freevc_EL01-NL01/freevc_EL01-NL01_281.wav" controls preload></audio> | <audio src="audio/BYEL02-BNL02/freevc_BYEL02-BNL02/freevc_BYEL02-NL08_281.wav" controls preload></audio> | <audio src="audio/EL08-NL08/freevc_EL08-NL08/freevc_EL08-NL08_281.wav" controls preload></audio> | <audio src="audio/EL06-NL06/freevc_EL06-NL06/freevc_EL06-NL06_281.wav" controls preload></audio> |
|===========|====================|====================|====================|====================|====================|
| Pseudo-Target |  + Seed-VC    | <audio src="audio/EL01-NL01_gen/EL01-seedvc_NL08-NL01_gen/EL01-seedvc_NL08-NL01_gen_281.wav" controls preload></audio> | <audio src="audio/BYEL02-BNL02_gen/BYEL02-seedvc_NL08-BNL02_gen/BYEL02-seedvc_NL08-BNL02_gen_281.wav" controls preload></audio> | <audio src="audio/EL08-NL08_gen/EL08-seedvc_NL01-NL08_gen/EL08-seedvc_NL01-NL08_gen_281.wav" controls preload></audio> | <audio src="audio/EL06-NL06_gen/EL06-seedvc_NL05-NL06_gen/EL06-seedvc_NL05-NL06_gen_281.wav" controls preload></audio> |
| Pseudo-Target |  + Vevo    | <audio src="audio/EL01-NL01_gen/EL01-vevotimbre_NL08-NL01_gen/EL01-vevotimbre_NL08-NL01_gen_281.wav" controls preload></audio> | <audio src="audio/BYEL02-BNL02_gen/BYEL02-vevotimbre_NL08-BNL02_gen/BYEL02-vevotimbre_NL08-BNL02_gen_281.wav" controls preload></audio> | <audio src="audio/EL08-NL08_gen/EL08-vevotimbre_NL01-NL08_gen/EL08-vevotimbre_NL01-NL08_gen_281.wav" controls preload></audio> | <audio src="audio/EL06-NL06_gen/EL06-vevotimbre_NL05-NL06_gen/EL06-vevotimbre_NL05-NL06_gen_281.wav" controls preload></audio> |
| Pseudo-Target |  + FreeVC    | <audio src="audio/EL01-NL01_gen/EL01-freevc_NL08-NL01_gen/EL01-freevc_NL08-NL01_gen_281.wav" controls preload></audio> | <audio src="audio/BYEL02-BNL02_gen/BYEL02-freevc_NL08-BNL02_gen/BYEL02-freevc_NL08-BNL02_gen_281.wav" controls preload></audio> | <audio src="audio/EL08-NL08_gen/EL08-freevc_NL01-NL08_gen/EL08-freevc_NL01-NL08_gen_281.wav" controls preload></audio> | <audio src="audio/EL06-NL06_gen/EL06-freevc_NL05-NL06_gen/EL06-freevc_NL05-NL06_gen_281.wav" controls preload></audio> |
|===========|====================|====================|====================|====================|====================|
| Cascade (Waveform) |  + Seed-VC   | <audio src="audio/EL01-NL08-NL01_waveform/seedvc_cnhu_EL01-NL08-NL01/seedvc_cnhu_EL01-NL08-NL01_281.wav" controls preload></audio> | <audio src="audio/BYEL02-NL08-BNL02_waveform/seedvc_cnhu_BYEL02-NL08-BNL02/seedvc_cnhu_BYEL02-NL08-BNL02_281.wav" controls preload></audio> | <audio src="audio/EL08-NL01-NL08_waveform/seedvc_cnhu_EL08-NL01-NL08/seedvc_cnhu_EL08-NL01-NL08_281.wav" controls preload></audio> | <audio src="audio/EL06-NL05-NL06_waveform/seedvc_cnhu_EL06-NL05-NL06/seedvc_cnhu_EL06-NL05-NL06_281.wav" controls preload></audio> |
| Cascade (Waveform) |  + Vevo   | <audio src="audio/EL01-NL08-NL01_waveform/cnhu_vevotimbre_EL01-NL08-NL01/cnhu_vevotimbre_EL01-NL08-NL01_281.wav" controls preload></audio> | <audio src="audio/BYEL02-NL08-BNL02_waveform/cnhu_vevotimbre_BYEL02-NL08-BNL02/cnhu_vevotimbre_BYEL02-NL08-BNL02_281.wav" controls preload></audio> | <audio src="audio/EL08-NL01-NL08_waveform/cnhu_vevotimbre_EL08-NL01-NL08/cnhu_vevotimbre_EL08-NL01-NL08_281.wav" controls preload></audio> | <audio src="audio/EL06-NL05-NL06_waveform/cnhu_vevotimbre_EL06-NL05-NL06/cnhu_vevotimbre_EL06-NL05-NL06_281.wav" controls preload></audio> |
| Cascade (Waveform) |  + FreeVC   | <audio src="audio/EL01-NL08-NL01_waveform/cnhu_freevc_EL01-NL08-NL01/cnhu_freevc_EL01-NL08-NL01_281.wav" controls preload></audio> | <audio src="audio/BYEL02-NL08-BNL02_waveform/cnhu_freevc_BYEL02-NL08-BNL02/cnhu_freevc_BYEL02-NL08-BNL02_281.wav" controls preload></audio> | <audio src="audio/EL08-NL01-NL08_waveform/cnhu_freevc_EL08-NL01-NL08/cnhu_freevc_EL08-NL01-NL08_281.wav" controls preload></audio> | <audio src="audio/EL06-NL05-NL06_waveform/cnhu_freevc_EL06-NL05-NL06/cnhu_freevc_EL06-NL05-NL06_281.wav" controls preload></audio> |
|===========|====================|====================|====================|====================|====================|
| Cascade (Feature) |  + Seed-VC   | <audio src="audio/EL01-NL08-NL01_feature/seedvc_cnhu_wovoc_EL01-NL08-NL01/seedvc_cnhu_wovoc_EL01-NL08-NL01_281.wav" controls preload></audio> | <audio src="audio/BYEL02-NL08-BNL02_feature/cnhu_seedvc_wov_BYEL02-NL08-BNL02/cnhu_seedvc_wov_BYEL02-NL08-BNL02_281.wav" controls preload></audio> | <audio src="audio/EL08-NL01-NL08_feature/cnhu_seedvc_wov_EL08-NL01-NL08/cnhu_seedvc_wov_EL08-NL01-NL08_281.wav" controls preload></audio> | <audio src="audio/EL06-NL05-NL06_feature/cnhu_seedvc_wov_EL06-NL05-NL06/cnhu_seedvc_wov_EL06-NL05-NL06_281.wav" controls preload></audio> |
| Cascade (Feature) |  + Vevo   | <audio src="audio/EL01-NL08-NL01_feature/vevotimbre_cnhu_wovoc_EL01-NL08-NL01/one_stage_vevotimbre_cnhu_EL01-NL08-NL01_281.wav" controls preload></audio> | <audio src="audio/BYEL02-NL08-BNL02_feature/cnhu_vevotimbre_wov_BYEL02-NL08-BNL02/cnhu_vevotimbre_wov_BYEL02-NL08-BNL02_281.wav" controls preload></audio> | <audio src="audio/EL08-NL01-NL08_feature/cnhu_vevotimbre_wov_EL08-NL01-NL08/cnhu_vevotimbre_wov_EL08-NL01-NL08_281.wav" controls preload></audio> | <audio src="audio/EL06-NL05-NL06_feature/cnhu_vevotimbre_wov_EL06-NL05-NL06/cnhu_vevotimbre_wov_EL06-NL05-NL06_281.wav" controls preload></audio> |
| Cascade (Feature) |  + FreeVC   | <audio src="audio/EL01-NL08-NL01_feature/cnhu_freevc_wovoc_EL01-NL08-NL01/cnhu_freevc_EL01-NL08-NL01_281.wav" controls preload></audio> | <audio src="audio/BYEL02-NL08-BNL02_feature/cnhu_freevc_wov_BYEL02-NL08-BNL02/cnhu_freevc_wov_BYEL02-NL08-BNL02_281.wav" controls preload></audio> | <audio src="audio/EL08-NL01-NL08_feature/cnhu_freevc_wov_EL08-NL01-NL08/cnhu_freevc_wov_EL08-NL01-NL08_281.wav" controls preload></audio> | <audio src="audio/EL06-NL05-NL06_feature/cnhu_freevc_wov_EL06-NL05-NL06/cnhu_freevc_wov_EL06-NL05-NL06_281.wav" controls preload></audio> |
|===========|====================|====================|====================|====================|====================|
| Refined Cascade (Feature) |  + Seed-VC   | <audio src="audio/EL01-NL08-NL01_finetune_feature/cnhu_seedvc_wov_dit400_EL01-NL08-NL01/cnhu_seedvc_wov_dit400_EL01-NL08-NL01_281.wav" controls preload></audio> | <audio src="audio/BYEL02-NL08-BNL02_finetune_feature/cnhu_seedvc_wov_dit600_BYEL02-NL08-BNL02/cnhu_seedvc_wov_dit600_BYEL02-NL08-BNL02_281.wav" controls preload></audio> | <audio src="audio/EL08-NL01-NL08_finetune_feature/cnhu_seedvc_wov_dit400_EL08-NL01-NL08/cnhu_seedvc_wov_dit400_EL08-NL01-NL08_281.wav" controls preload></audio> | <audio src="audio/EL06-NL05-NL06_finetune_feature/cnhu_seedvc_wov_dit100_EL06-NL05-NL06/cnhu_seedvc_wov_dit100_EL06-NL05-NL06_281.wav" controls preload></audio> |


**sample 2**

* transcription: 電視報導那裡發生地震 (dian shi bao dao na li fa sheng di zhen)

| Category |   System  |        NL01        |        BNL02         |         NL08        |        NL06         |
|:---------:|:------------------:|:-------------------:|:-------------------:|:-------------------:|:-------------------:|
| Input | EL (Unprocessed) | <audio src="audio/EL_baselines/EL01v4/EL01v4_282.wav" controls preload></audio> | <audio src="audio/EL_baselines/BYEL02/BYEL02_282.wav" controls preload></audio> | <audio src="audio/EL_baselines/EL08v4/EL08v4_282.wav" controls preload></audio> | <audio src="audio/EL_baselines/EL06v4/EL06v4_282.wav" controls preload></audio> |
| Input | Target speech | <audio src="audio/NL_target/NL01v4/NL01v4_282.wav" controls preload></audio> | <audio src="audio/NL_target/BNL02/BNL02_282.wav" controls preload></audio> | <audio src="audio/NL_target/NL08v4/NL08v4_282.wav" controls preload></audio> | <audio src="audio/NL_target/NL06v4/NL06v4_282.wav" controls preload></audio> |
|===========|====================|====================|====================|====================|====================|
| Baselines |  Supervised ELVC  | <audio src="audio/EL01-NL01/LLE_cnhu_EL01-NL01/LLE_cnhu_EL01-NL01_282.wav" controls preload></audio> | <audio src="audio/BYEL02-BNL02/LLE_BYEL02-BNL02_cnhu/LLE_BYEL02-BNL02_cnhu_282.wav" controls preload></audio> | <audio src="audio/EL08-NL08/LLE_EL08-NL08_cnhu/LLE_EL08-NL08_cnhu_282.wav" controls preload></audio> | <audio src="audio/EL06-NL06/LLE_EL06_NL06_cnhu/LLE_EL06_NL06_cnhu_282.wav" controls preload></audio> |
| Baselines |  Direct Zero-Shot (Seed-VC)   | <audio src="audio/EL01-NL01/seedvc_EL01-NL01/seedvc_EL01-NL01_282.wav" controls preload></audio> | <audio src="audio/BYEL02-BNL02/seedvc_BYEL02-BNL02/seedvc_BYEL02-BNL02_282.wav" controls preload></audio> |<audio src="audio/EL08-NL08/seedvc_EL08-NL08/seedvc_EL08-NL08_282.wav" controls preload></audio> | <audio src="audio/EL06-NL06/seedvc_EL06-NL06/seedvc_EL06-NL06_282.wav" controls preload></audio> |
| Baselines |  Direct Zero-Shot (Vevo)    | <audio src="audio/EL01-NL01/vevotimbre_EL01-NL01/vevotimbre_EL01-NL01_282.wav" controls preload></audio> | <audio src="audio/BYEL02-BNL02/vevotimbre_BYEL02-BNL02/vevotimbre_BYEL02-BNL02_282.wav" controls preload></audio> | <audio src="audio/EL08-NL08/vevotimbre_EL08-NL08/vevotimbre_EL08-NL08_282.wav" controls preload></audio> | <audio src="audio/EL06-NL06/vevotimbre_EL06-NL06/vevotimbre_EL06-NL06_282.wav" controls preload></audio> |
| Baselines |  Direct Zero-Shot (FreeVC)   | <audio src="audio/EL01-NL01/freevc_EL01-NL01/freevc_EL01-NL01_282.wav" controls preload></audio> | <audio src="audio/BYEL02-BNL02/freevc_BYEL02-BNL02/freevc_BYEL02-NL08_282.wav" controls preload></audio> | <audio src="audio/EL08-NL08/freevc_EL08-NL08/freevc_EL08-NL08_282.wav" controls preload></audio> | <audio src="audio/EL06-NL06/freevc_EL06-NL06/freevc_EL06-NL06_282.wav" controls preload></audio> |
|===========|====================|====================|====================|====================|====================|
| Pseudo-Target |  + Seed-VC    | <audio src="audio/EL01-NL01_gen/EL01-seedvc_NL08-NL01_gen/EL01-seedvc_NL08-NL01_gen_282.wav" controls preload></audio> | <audio src="audio/BYEL02-BNL02_gen/BYEL02-seedvc_NL08-BNL02_gen/BYEL02-seedvc_NL08-BNL02_gen_282.wav" controls preload></audio> | <audio src="audio/EL08-NL08_gen/EL08-seedvc_NL01-NL08_gen/EL08-seedvc_NL01-NL08_gen_282.wav" controls preload></audio> | <audio src="audio/EL06-NL06_gen/EL06-seedvc_NL05-NL06_gen/EL06-seedvc_NL05-NL06_gen_282.wav" controls preload></audio> |
| Pseudo-Target |  + Vevo    | <audio src="audio/EL01-NL01_gen/EL01-vevotimbre_NL08-NL01_gen/EL01-vevotimbre_NL08-NL01_gen_282.wav" controls preload></audio> | <audio src="audio/BYEL02-BNL02_gen/BYEL02-vevotimbre_NL08-BNL02_gen/BYEL02-vevotimbre_NL08-BNL02_gen_282.wav" controls preload></audio> | <audio src="audio/EL08-NL08_gen/EL08-vevotimbre_NL01-NL08_gen/EL08-vevotimbre_NL01-NL08_gen_282.wav" controls preload></audio> | <audio src="audio/EL06-NL06_gen/EL06-vevotimbre_NL05-NL06_gen/EL06-vevotimbre_NL05-NL06_gen_282.wav" controls preload></audio> |
| Pseudo-Target |  + FreeVC    | <audio src="audio/EL01-NL01_gen/EL01-freevc_NL08-NL01_gen/EL01-freevc_NL08-NL01_gen_282.wav" controls preload></audio> | <audio src="audio/BYEL02-BNL02_gen/BYEL02-freevc_NL08-BNL02_gen/BYEL02-freevc_NL08-BNL02_gen_282.wav" controls preload></audio> | <audio src="audio/EL08-NL08_gen/EL08-freevc_NL01-NL08_gen/EL08-freevc_NL01-NL08_gen_282.wav" controls preload></audio> | <audio src="audio/EL06-NL06_gen/EL06-freevc_NL05-NL06_gen/EL06-freevc_NL05-NL06_gen_282.wav" controls preload></audio> |
|===========|====================|====================|====================|====================|====================|
| Cascade (Waveform) |  + Seed-VC   | <audio src="audio/EL01-NL08-NL01_waveform/seedvc_cnhu_EL01-NL08-NL01/seedvc_cnhu_EL01-NL08-NL01_282.wav" controls preload></audio> | <audio src="audio/BYEL02-NL08-BNL02_waveform/seedvc_cnhu_BYEL02-NL08-BNL02/seedvc_cnhu_BYEL02-NL08-BNL02_282.wav" controls preload></audio> | <audio src="audio/EL08-NL01-NL08_waveform/seedvc_cnhu_EL08-NL01-NL08/seedvc_cnhu_EL08-NL01-NL08_282.wav" controls preload></audio> | <audio src="audio/EL06-NL05-NL06_waveform/seedvc_cnhu_EL06-NL05-NL06/seedvc_cnhu_EL06-NL05-NL06_282.wav" controls preload></audio> |
| Cascade (Waveform) |  + Vevo   | <audio src="audio/EL01-NL08-NL01_waveform/cnhu_vevotimbre_EL01-NL08-NL01/cnhu_vevotimbre_EL01-NL08-NL01_282.wav" controls preload></audio> | <audio src="audio/BYEL02-NL08-BNL02_waveform/cnhu_vevotimbre_BYEL02-NL08-BNL02/cnhu_vevotimbre_BYEL02-NL08-BNL02_282.wav" controls preload></audio> | <audio src="audio/EL08-NL01-NL08_waveform/cnhu_vevotimbre_EL08-NL01-NL08/cnhu_vevotimbre_EL08-NL01-NL08_282.wav" controls preload></audio> | <audio src="audio/EL06-NL05-NL06_waveform/cnhu_vevotimbre_EL06-NL05-NL06/cnhu_vevotimbre_EL06-NL05-NL06_282.wav" controls preload></audio> |
| Cascade (Waveform) |  + FreeVC   | <audio src="audio/EL01-NL08-NL01_waveform/cnhu_freevc_EL01-NL08-NL01/cnhu_freevc_EL01-NL08-NL01_282.wav" controls preload></audio> | <audio src="audio/BYEL02-NL08-BNL02_waveform/cnhu_freevc_BYEL02-NL08-BNL02/cnhu_freevc_BYEL02-NL08-BNL02_282.wav" controls preload></audio> | <audio src="audio/EL08-NL01-NL08_waveform/cnhu_freevc_EL08-NL01-NL08/cnhu_freevc_EL08-NL01-NL08_282.wav" controls preload></audio> | <audio src="audio/EL06-NL05-NL06_waveform/cnhu_freevc_EL06-NL05-NL06/cnhu_freevc_EL06-NL05-NL06_282.wav" controls preload></audio> |
|===========|====================|====================|====================|====================|====================|
| Cascade (Feature) |  + Seed-VC   | <audio src="audio/EL01-NL08-NL01_feature/seedvc_cnhu_wovoc_EL01-NL08-NL01/seedvc_cnhu_wovoc_EL01-NL08-NL01_282.wav" controls preload></audio> | <audio src="audio/BYEL02-NL08-BNL02_feature/cnhu_seedvc_wov_BYEL02-NL08-BNL02/cnhu_seedvc_wov_BYEL02-NL08-BNL02_282.wav" controls preload></audio> | <audio src="audio/EL08-NL01-NL08_feature/cnhu_seedvc_wov_EL08-NL01-NL08/cnhu_seedvc_wov_EL08-NL01-NL08_282.wav" controls preload></audio> | <audio src="audio/EL06-NL05-NL06_feature/cnhu_seedvc_wov_EL06-NL05-NL06/cnhu_seedvc_wov_EL06-NL05-NL06_282.wav" controls preload></audio> |
| Cascade (Feature) |  + Vevo   | <audio src="audio/EL01-NL08-NL01_feature/vevotimbre_cnhu_wovoc_EL01-NL08-NL01/one_stage_vevotimbre_cnhu_EL01-NL08-NL01_282.wav" controls preload></audio> | <audio src="audio/BYEL02-NL08-BNL02_feature/cnhu_vevotimbre_wov_BYEL02-NL08-BNL02/cnhu_vevotimbre_wov_BYEL02-NL08-BNL02_282.wav" controls preload></audio> | <audio src="audio/EL08-NL01-NL08_feature/cnhu_vevotimbre_wov_EL08-NL01-NL08/cnhu_vevotimbre_wov_EL08-NL01-NL08_282.wav" controls preload></audio> | <audio src="audio/EL06-NL05-NL06_feature/cnhu_vevotimbre_wov_EL06-NL05-NL06/cnhu_vevotimbre_wov_EL06-NL05-NL06_282.wav" controls preload></audio> |
| Cascade (Feature) |  + FreeVC   | <audio src="audio/EL01-NL08-NL01_feature/cnhu_freevc_wovoc_EL01-NL08-NL01/cnhu_freevc_EL01-NL08-NL01_282.wav" controls preload></audio> | <audio src="audio/BYEL02-NL08-BNL02_feature/cnhu_freevc_wov_BYEL02-NL08-BNL02/cnhu_freevc_wov_BYEL02-NL08-BNL02_282.wav" controls preload></audio> | <audio src="audio/EL08-NL01-NL08_feature/cnhu_freevc_wov_EL08-NL01-NL08/cnhu_freevc_wov_EL08-NL01-NL08_282.wav" controls preload></audio> | <audio src="audio/EL06-NL05-NL06_feature/cnhu_freevc_wov_EL06-NL05-NL06/cnhu_freevc_wov_EL06-NL05-NL06_282.wav" controls preload></audio> |
|===========|====================|====================|====================|====================|====================|
| Refined Cascade (Feature) |  + Seed-VC   | <audio src="audio/EL01-NL08-NL01_finetune_feature/cnhu_seedvc_wov_dit400_EL01-NL08-NL01/cnhu_seedvc_wov_dit400_EL01-NL08-NL01_282.wav" controls preload></audio> | <audio src="audio/BYEL02-NL08-BNL02_finetune_feature/cnhu_seedvc_wov_dit600_BYEL02-NL08-BNL02/cnhu_seedvc_wov_dit600_BYEL02-NL08-BNL02_282.wav" controls preload></audio> | <audio src="audio/EL08-NL01-NL08_finetune_feature/cnhu_seedvc_wov_dit400_EL08-NL01-NL08/cnhu_seedvc_wov_dit400_EL08-NL01-NL08_282.wav" controls preload></audio> | <audio src="audio/EL06-NL05-NL06_finetune_feature/cnhu_seedvc_wov_dit100_EL06-NL05-NL06/cnhu_seedvc_wov_dit100_EL06-NL05-NL06_282.wav" controls preload></audio> |


## Reference

[^first]: Li, F.R., Hwang, H.T., Yen, M.C., Lo, M.T., Tsao, Y., Wang, H.M.: Improving exemplar-based electrolaryngeal speech voice conversion via robust content representations. In: Proc. APSIPA (2025)
[^second]: Seed-VC GitHub: https://github.com/Plachtaa/seed-vc
[^third]: FreeVC GitHub: https://github.com/OlaWod/FreeVC
[^fourth]: Vevo GitHub: https://github.com/open-mmlab/Amphion/tree/main/models/vc/vevo


