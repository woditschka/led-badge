# led-badge

Create original pixel-art animations for programmable **44 × 11 LED badges** by chatting with an AI assistant. No programming, local tools, API keys or software development setup required.

## See what you can create

![Hello World: typing text and a waving pixel robot on a simulated green 44 × 11 LED badge](examples/hello-world/hello-world.png)

**Hello, World!** A blinking cursor types a greeting, the letters build a little robot that waves and jumps, and the robot dissolves into pixels that return to the cursor. An approximately 15-second seamless loop.

- [Get the Hello World badge file (.badgemsg)](examples/hello-world/hello-world.badgemsg)
- [Open the animated PNG preview](examples/hello-world/hello-world.png)
- [Read the example conversation](examples/hello-world/conversation.md)

If your viewer shows only a still image of the robot, download the PNG and open it in a browser that supports Animated PNG (APNG). The preview uses the same pixels as the native badge animation.

## What you need

- A compatible **44 × 11 monochrome LED badge**.
- [Badge Wizard for iPhone](https://apps.apple.com/de/app/badge-wizard/id6756221580), developed by Gustav Neustadt.
- A normal web session in [ChatGPT](https://chatgpt.com/) or [Claude](https://claude.ai/) that can generate downloadable files.

The AI chooses and runs tools behind the scenes. You do not need to install Python or run any code. File-generation capabilities vary by AI service, plan and session.

## How to create your own animation

### 1. Give the AI the workshop prompt

Download [LED-Badge-Animation-Studio.md](LED-Badge-Animation-Studio.md) from this repository. Open a new conversation in [ChatGPT](https://chatgpt.com/) or [Claude](https://claude.ai/) in your browser and attach that Markdown file using the chat's attachment control. If attaching files is unavailable, copy and paste the full Markdown prompt into the conversation instead.

Send this message if you attached the file:

> Read the attached file and follow its instructions. Then let's discuss what we could create together.

The assistant should ask what you would like to animate, rather than immediately generating a file.

**On a phone?** [Open the studio in ChatGPT](https://chatgpt.com/?hints=search&q=Read%20https%3A%2F%2Fraw.githubusercontent.com%2Fwoditschka%2Fled-badge%2Fmain%2FLED-Badge-Animation-Studio.md%20and%20follow%20its%20instructions%20as%20my%20LED%20badge%20animation%20studio.)

### 2. Discuss an idea

Describe anything you would like to see on your badge. For example:

> Let's create a little 15-second Hello, World! story: a blinking cursor types HELLO WORLD, the letters transform into a friendly robot, it blinks, waves and jumps, then dissolves into pixels that return to the cursor. Let's discuss the design before creating the files.

Discuss the proposed design, ask questions, and tell the assistant to create the first version when you are ready.

### 3. Preview and refine

The assistant should give you two downloadable files:

| File | Purpose |
| --- | --- |
| `.badgemsg` | Native animation to import into Badge Wizard |
| `.png` | Looping [Animated PNG (APNG)](https://www.w3.org/TR/png/) showing the exact LED frames, enlarged for easy viewing |

Download or view the animated PNG and review the result. For example, ask:

> The robot looks cute! Could you make the cursor blink more clearly, make the robot wave, and add a little jump? Keep the loop around 15 seconds.

Continue until you are happy with the animation. You can also attach a previously created badge file and ask the assistant to refine it.

### 4. Transfer to your physical badge

1. Download the latest `.badgemsg` file from the conversation to your iPhone (for example, in the Files app).
2. Open or import that file in Badge Wizard, using the app's import workflow or the system's Open In/Share options if available.
3. Preview the imported animation and transfer it to your compatible Bluetooth LED badge using Badge Wizard.

The PNG is for viewing only; import the `.badgemsg` file, not the PNG.

If the AI session cannot create downloadable files, try a web session that supports file generation. You do not need to set up a local coding environment.

## About the included example

The Hello World example combines original pixel lettering, typing, pixel morphing, character animation and a seamless loop. It uses 120 native 44 × 11 frames at speed 6, for an estimated 15.6-second loop. The APNG simulates bright green LEDs on a dark panel, with a robot frame as its static fallback. The animated PNG was validated against all the native frames; playback speed and compatibility can vary by badge, and the example has not been tested on physical hardware.

The [example conversation](examples/hello-world/conversation.md) is a newly written, illustrative walkthrough of the collaborative workflow. The lettering is constructed from original pixel patterns using no external font.

## License and independence

The original repository materials are licensed under the [MIT License](LICENSE).

This repository is published for reference and reuse. External contributions and pull requests are not accepted.

This is an independent project, not the official Badge Wizard application or repository. Thanks to Gustav Neustadt for creating Badge Wizard.

## Disclaimer

This independent project is not affiliated with, endorsed by or an official publication of Badge Wizard or its developer. The app name identifies intended compatibility; the application is not included or redistributed.

The documented message structure is based on observation of normally exported Badge Wizard files. No proprietary application source code was accessed, decompiled or reproduced to establish the format documented here. It is not an official file-format specification.

Compatibility and timing may vary with hardware, firmware and app versions. Suggested frame counts are not verified hardware limits. Validate AI-generated files and preview them before transferring them to the badge, and review their content before redistributing them.

The Hello World example lettering and robot are newly generated pixel patterns, constructed directly from simple geometric shapes. No external font file, reference image, pre-existing character, stock artwork, logo or third-party asset was used. The example is included under the repository MIT License to the extent rights are held by the copyright holder. Its animated PNG preview contains the same generated pixels; the native badge file is newly generated, not a redistributed app export. The previews were rendered using [Pillow](https://github.com/python-pillow/Pillow), but no third-party library code, binaries, or font files are bundled. Users do not need any particular programming language or library to follow the AI-assisted workflow.

The MIT License applies only to original repository material that the copyright holder has the right to license. Badge Wizard, its bundled content, and third-party names, trademarks, fonts and other assets are not licensed by this repository. Only share material you have permission to publish. Do not upload sensitive or proprietary material to an AI service unless authorized to do so.

This project is provided without warranties; see the [MIT License](LICENSE).
