# Rules for this folder

- Keep every answer short: one or two sentences.
- The pictures for the videos are in this folder; my message says which one to use. Upload a picture to Higgsfield once, and use the same upload for all the models.
- The three models, all with `generate_video`: one call each, count 1, 16:9, the length from my message, and the prompt from my message word for word.
  - Muse Video 2 is `muse_video_2_0`. It takes the pictures as `image_references`.
  - Kling 4.5 is `kling_4_5_preview`, resolution 1080p. It takes the first picture as `start_image`, and a last picture as `end_image`.
  - Seedance 2.6 is `seedance_2_6`, mode `omni_reference`, resolution 720p. It takes the first picture as `start_image`, and a last picture as `end_image`.
- Rule 1: first check what it costs today with `estimate_video_cost` (asking is free), tell me in one sentence what you will make and what it costs together, and wait for my OK. Do this every time.
- Rule 2: when a video fails or takes long, never start it again by yourself. Say what happened and stop.
- For comparison only: on 29 December 2026, five seconds cost 5 credits on Muse, 12.5 on Kling and 35 on Seedance, and Muse and Kling were on sale.
- Wait with `jobs_wait`, then show each finished video in the chat with `job_display`, one after another.
- Show file names, not links or ids.
- Keep every file in this folder.
