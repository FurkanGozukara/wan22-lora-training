<!-- SECOURSES:START -->
<div align="center">

# Wan 2.2 LoRA Training Guide With Musubi Tuner

**An archived community guide for training Wan 2.2 LoRAs with Musubi Tuner on a rented GPU, plus the SECourses video tutorial and app for training on your own PC or in the cloud.**

<a href="https://www.patreon.com/c/SECourses"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="SECourses on Patreon"></a>
<a href="https://furkangozukara.com/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=ocEkhAsPOs4"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **SECourses keeps this copy for its Patreon members.** Our own 1-click installers, apps and updates are on Patreon: **[SECourses on Patreon](https://www.patreon.com/c/SECourses)**
>
> Questions? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).
>
> Original project: [obsxrver/wan-training-webui](https://github.com/obsxrver/wan-training-webui)

This guide was written by the Civitai author AI_Characters and archived by obsxrver. It lists the commands to install Musubi Tuner, download the Wan 2.2 models and train the high noise and low noise parts of a LoRA.

SECourses has its own Wan 2.2 tutorial, based on more than 64 test trainings, and a Musubi Tuner app with ready presets, so that you can train without typing commands.

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=ocEkhAsPOs4"><img src="https://img.youtube.com/vi/ocEkhAsPOs4/maxresdefault.jpg" width="100%" alt="The Complete Wan 2.2 Training Tutorial: T2I, T2V and I2V LoRAs With One-Click Installers"></a><br><a href="https://www.youtube.com/watch?v=ocEkhAsPOs4"><b>The Complete Wan 2.2 Training Tutorial: T2I, T2V and I2V LoRAs With One-Click Installers</b></a><br><a href="https://furkangozukara.com/videos/wan-2-2-complete-training-tutorial-text-to-image-text-to-video-image/">Chapters, notes and transcript</a></td>
</tr>
</table>

## 📖 Guides on furkangozukara.com

- [Wan 2.2 Local Video Generation Requirements and Setup Guide](https://furkangozukara.com/guides/wan-2-2-local-video-generation-guide/): Wan 2.2 local video generation requirements explained, with VRAM per model, supported GPUs, Windows software and the fastest 1-click SwarmUI and Wan2GP setups.
- [How to Train a LoRA on a Low VRAM GPU (6 GB and 8 GB)](https://furkangozukara.com/guides/train-lora-on-low-vram-gpu/): Train LoRA on low VRAM GPU cards with 6 GB or 8 GB. See which models and trainers fit, how block swap and FP8 cut VRAM, and how to free VRAM before you start.
- [LoRA Training & AI Model Fine Tuning 2027: Train Your Own AI](https://furkangozukara.com/courses/lora-training-and-ai-model-fine-tuning-2027-train-your-own-ai/): Fine-tune FLUX, Qwen Image, Wan 2.2, SDXL, Z-Image, LTX, Krea 2: LoRA & DoRA for AI image generation and video.
- [LoRA and Fine-Tuning Training: Kohya, Musubi Tuner, OneTrainer, AI Toolkit](https://furkangozukara.com/topics/lora-training/): Train your own LoRAs and full checkpoints (FLUX, Qwen Image, Wan, SDXL, SD 1.5): 1-click trainer installers, the best configs, full tutorials and our training research.

## 🧩 Related SECourses apps and posts

- **[Musubi Tuner App: 1-Click LoRA & Fine-Tune Training With 435 Presets](https://www.patreon.com/posts/137551634)**: SECourses Musubi Tuner trains LoRAs and full fine-tunes of Qwen Image, Wan 2.2, FLUX 2, Z Image and LTX 2.3 on Windows or cloud GPUs with 435 ready presets. ([guide](https://furkangozukara.com/apps/musubi-tuner-app-1-click-lora-fine-tune-training-with-435-presets/))
- **[Wan 2.2 LoRA Training Tutorial: Text to Image & Video, Windows & Cloud](https://www.patreon.com/posts/146364344)**: Wan 2.2 complete LoRA training tutorial with Musubi Tuner, based on over 64 trainings; the ready configs train locally on GPUs with as little as 6 GB VRAM. ([guide](https://furkangozukara.com/apps/wan-2-2-lora-training-tutorial-text-to-image-video-windows-cloud/))

## ❓ Questions and answers

**How much VRAM does Wan 2.2 LoRA training need?**

The ready SECourses configs train locally on GPUs with as little as 6 GB of VRAM.

**Is there an app for Wan 2.2 LoRA training?**

Yes. The [Musubi Tuner App on Patreon](https://www.patreon.com/posts/137551634) has a web page and presets for each GPU size.

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

---

## Original project README

<!-- SECOURSES:END -->

# WAN2.2 LoRa Training Workflow TLDR - AI_Characters
(I did not make this guide, I am just archiving it for reference because it is very good. Original author: https://civitai.com/user/AI_Characters)

The basis for this workflow is my original WAN2.1 training guide: [My WAN2.1 LoRa training workflow TLDR | Civitai](https://civitai.com/articles/4996/my-wan21-lora-training-workflow-tldr)

In this new article, I will explain only the necessary differences between WAN2.2 and WAN2.1 training.

For everything else, consult the old guide.

## 1. Dataset and Captions

No differences.

## 2. VastAI

New command:

```bash
git clone --recursive https://github.com/kohya-ss/musubi-tuner.git
cd musubi-tuner
git checkout feature-wan-2-2
git checkout d0a193061a23a51c90664282205d753605a641c1
apt install -y libcudnn8=8.9.7.29-1+cuda12.2 libcudnn8-dev=8.9.7.29-1+cuda12.2 --allow-change-held-packages
python3 -m venv venv
source venv/bin/activate
pip install -e .
pip install protobuf
pip install six
pip install torch==2.7.0 torchvision==0.22.0 xformers==0.0.30 --index-url https://download.pytorch.org/whl/cu128
```

Downloading the necessary models:

```bash
huggingface-cli download Wan-AI/Wan2.1-I2V-14B-720P models_t5_umt5-xxl-enc-bf16.pth --local-dir models/text_encoders
huggingface-cli download Comfy-Org/Wan_2.1_ComfyUI_repackaged split_files/vae/wan_2.1_vae.safetensors --local-dir models/vae
huggingface-cli download Comfy-Org/Wan_2.2_ComfyUI_Repackaged split_files/diffusion_models/wan2.2_t2v_high_noise_14B_fp16.safetensors --local-dir models/diffusion_models
huggingface-cli download Comfy-Org/Wan_2.2_ComfyUI_Repackaged split_files/diffusion_models/wan2.2_t2v_low_noise_14B_fp16.safetensors --local-dir models/diffusion_models
```

Put your images and captions into `/workspace/musubi-tuner/dataset/`.

Create the following `dataset.toml` and put it into `/workspace/musubi-tuner/dataset/`:

```toml
# resolution, caption_extension, batch_size, num_repeats, enable_bucket, bucket_no_upscale should be set in either general or datasets
# otherwise, the default values will be used for each item
# general configurations
[general]
resolution = [960 , 960]
caption_extension = ".txt"
batch_size = 1
enable_bucket = true
bucket_no_upscale = false

[[datasets]]
image_directory = "/workspace/musubi-tuner/dataset"
cache_directory = "/workspace/musubi-tuner/dataset/cache"
num_repeats = 1 # optional, default is 1. Number of times to repeat the dataset. Useful to balance the multiple datasets with different sizes.
# other datasets can be added here. each dataset can have different configurations
```

## 4. Training

Use the following command whenever you open a new terminal window (in order to activate the venv and be in the correct folder):

```bash
cd /workspace/musubi-tuner
source venv/bin/activate
```

Run the following command to create the necessary latents for the training (needs to be rerun every time you change the dataset/captions):

```bash
python src/musubi_tuner/wan_cache_latents.py --dataset_config /workspace/musubi-tuner/dataset/dataset.toml --vae /workspace/musubi-tuner/models/vae/split_files/vae/wan_2.1_vae.safetensors
```

Run the following command to create the necessary text encoder cache for the training (needs to be rerun every time you change the dataset/captions):

```bash
python src/musubi_tuner/wan_cache_text_encoder_outputs.py --dataset_config /workspace/musubi-tuner/dataset/dataset.toml --t5 /workspace/musubi-tuner/models/text_encoders/models_t5_umt5-xxl-enc-bf16.pth
```

Run `accelerate config` once before training (select "no" for all options).

### High-noise training command:

```bash
accelerate launch --num_cpu_threads_per_process 1 src/musubi_tuner/wan_train_network.py \
--task t2v-A14B \
--dit /workspace/musubi-tuner/models/diffusion_models/split_files/diffusion_models/wan2.2_t2v_high_noise_14B_fp16.safetensors \
--vae /workspace/musubi-tuner/models/vae/split_files/vae/wan_2.1_vae.safetensors \
--t5 /workspace/musubi-tuner/models/text_encoders/models_t5_umt5-xxl-enc-bf16.pth \
--dataset_config /workspace/musubi-tuner/dataset/dataset.toml \
--xformers \
--mixed_precision fp16 \
--fp8_base \
--optimizer_type adamw \
--learning_rate 3e-4 \
--gradient_checkpointing \
--gradient_accumulation_steps 1 \
--max_data_loader_n_workers 2 \
--network_module networks.lora_wan \
--network_dim 16 \
--network_alpha 16 \
--timestep_sampling shift \
--discrete_flow_shift 1.0 \
--max_train_epochs 100 \
--save_every_n_epochs 100 \
--seed 5 \
--optimizer_args weight_decay=0.1 \
--max_grad_norm 0 \
--lr_scheduler polynomial \
--lr_scheduler_power 8 \
--lr_scheduler_min_lr_ratio="5e-5" \
--output_dir /workspace/musubi-tuner/output \
--output_name WAN2.2-HighNoise_SmartphoneSnapshotPhotoReality_v3_by-AI_Characters \
--metadata_title WAN2.2-HighNoise_SmartphoneSnapshotPhotoReality_v3_by-AI_Characters \
--metadata_author AI_Characters \
--preserve_distribution_shape \
--min_timestep 875 \
--max_timestep 1000
```

### Low-noise training command:

```bash
accelerate launch --num_cpu_threads_per_process 1 src/musubi_tuner/wan_train_network.py \
--task t2v-A14B \
--dit /workspace/musubi-tuner/models/diffusion_models/split_files/diffusion_models/wan2.2_t2v_low_noise_14B_fp16.safetensors \
--vae /workspace/musubi-tuner/models/vae/split_files/vae/wan_2.1_vae.safetensors \
--t5 /workspace/musubi-tuner/models/text_encoders/models_t5_umt5-xxl-enc-bf16.pth \
--dataset_config /workspace/musubi-tuner/dataset/dataset.toml \
--xformers \
--mixed_precision fp16 \
--fp8_base \
--optimizer_type adamw \
--learning_rate 3e-4 \
--gradient_checkpointing \
--gradient_accumulation_steps 1 \
--max_data_loader_n_workers 2 \
--network_module networks.lora_wan \
--network_dim 16 \
--network_alpha 16 \
--timestep_sampling shift \
--discrete_flow_shift 1.0 \
--max_train_epochs 100 \
--save_every_n_epochs 100 \
--seed 5 \
--optimizer_args weight_decay=0.1 \
--max_grad_norm 0 \
--lr_scheduler polynomial \
--lr_scheduler_power 8 \
--lr_scheduler_min_lr_ratio="5e-5" \
--output_dir /workspace/musubi-tuner/output \
--output_name WAN2.2-LowNoise_SmartphoneSnapshotPhotoReality_v3_by-AI_Characters \
--metadata_title WAN2.2-LowNoise_SmartphoneSnapshotPhotoReality_v3_by-AI_Characters \
--metadata_author AI_Characters \
--preserve_distribution_shape \
--min_timestep 0 \
--max_timestep 875
```
