# My phone story

[한국어](README.ko.md)

This template turns one text file into a story inside a phone, at your own address. You install nothing and do everything in the browser. It runs on [Phone-Anything](https://github.com/taejs/Phone-Anything).

## Put it at your own address

You need a GitHub account. A free one is enough.

1. Open [Create a new repository](https://github.com/new?template_name=Phone-Anything-starter&template_owner=taejs). Type a name, choose **Public**, and press **Create repository**. The name becomes the address: `my-story` gives you `https://your-name.github.io/my-story/`.
2. In the new repository, go to **Settings → Pages**. Set **Source** to **GitHub Actions**.
3. In the **Code** tab, open `story.en.md` and press the pencil. Change the parts marked `[1]`, `[2]` and `[3]`, then press **Commit changes**.
4. In the **Actions** tab, wait until the top line turns green. Open that line to find your address.

The first run, right after you create the repository, ends with a red X because step 2 is not done yet. Leave it and go on.

Anyone can read the story file in a public repository, endings included.

## When you want to change something

| To do this | Do this |
|---|---|
| Change the story | Edit `story.en.md` and commit. Your address updates in a minute or two |
| Change a picture | In the `images` folder, choose **Add file → Upload files**. Write the new name after `picture:` in the story file |
| Change the colors | Edit `theme.json` for the whole phone, or `themes/messages.json` for the Messages app |
| Remove the Korean version | Open `story.ko.md`, then choose **⋯ → Delete file** at the top right. If you keep it, Korean browsers show the sample story |

If you see a red X in Actions, open that line. It lists the lines that are wrong and how to fix them. The version you published before stays online.

The [format guide](https://github.com/taejs/Phone-Anything/blob/main/docs/FORMAT.en.md) covers everything you can write in the story file.

Do not use real people, real brands, or login and payment screens. The [Phone-Anything README](https://github.com/taejs/Phone-Anything#rules-for-stories) explains why.

You can change and reuse the text and pictures in this template without credit (CC0). A story you write is yours.
