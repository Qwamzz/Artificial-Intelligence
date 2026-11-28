# Artificial Intelligence Projects

Apps that put generative models behind a simple, friendly interface.

| Project | What it does | Stack |
|---|---|---|
| [Dreamy Image Generator](Dreamy-AI-Image-Generator) | Turns a text prompt into an image | React, TypeScript, Vite, Tailwind CSS, shadcn/ui, Replicate API |

## Dreamy Image Generator

<img width="643" alt="Dreamy image generator interface" src="https://github.com/user-attachments/assets/f05d61df-f823-4119-bd0b-c9cf6d6a978e" />

You type a description, and the app sends it to a text-to-image model hosted on
[Replicate](https://replicate.com/). It then polls the prediction until the image
is ready and shows the result.

- **Bring your own key:** you paste your Replicate API token into the app. It is
  saved in your browser's local storage, not in the code or the repository.
- **Async prediction flow:** the app creates a prediction, then checks its status
  until it succeeds or fails, with loading and error states along the way.
- **Clean UI:** built with shadcn/ui components and Tailwind CSS, with toast
  notifications for feedback.

### Running it locally

You need [Node.js](https://nodejs.org/) and a
[Replicate API token](https://replicate.com/account/api-tokens).

```bash
git clone https://github.com/Qwamzz/Artificial-Intelligence-Projects.git
cd Artificial-Intelligence-Projects/Dreamy-AI-Image-Generator
npm install
npm run dev
```

Open the local address Vite prints, paste your token, and enter a prompt.
