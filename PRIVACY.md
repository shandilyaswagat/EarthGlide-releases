# EarthGlide privacy policy

Last updated 19 December 2026

EarthGlide is made by Talvioh. This page covers the EarthGlide app for Windows, whether you got it from the Microsoft Store or from GitHub. (The Talvioh website has [its own policy](https://talvioh.vercel.app/privacy).)

## The short version

- EarthGlide has no account and no ads. The only thing Talvioh receives is anonymous usage counts (below), and you can switch those off. If you buy a license, Dodo Payments handles the purchase and checks your key (below).
- To do a task, it sends what it needs to the AI **you** picked, and only while a task or Live session is running.
- With an AI that runs on your PC (Ollama, LM Studio) and voice set to *On this PC*, nothing about your tasks leaves your computer.
- Your keys and logs stay on your PC.

## What goes where

**While a task runs**, EarthGlide sends the AI you chose in Settings:

- a screenshot of the screen it's working on (or only the one app you share, if you turned that on in Settings › Privacy; anything you keep off-limits is blanked out),
- the names of the buttons and fields in the app in front,
- what you asked, typed or said.

The AI provider handles that under its own privacy policy (for example Google for Gemini, OpenAI, Anthropic, xAI, OpenRouter, Groq, Mistral or DeepSeek, or the address you set for a custom one). Optional features use the same AI, so the data goes nowhere else: the double-check before unclear clicks and finding things by description.

**Your voice.** When you hold the talk shortcut, the recording goes to your AI provider to turn it into text, or stays on your PC if *Understand Speech* is set to *On this PC* (a Whisper server on your own computer). In Live mode your voice and a live view of the screen go to Google Gemini Live, or to OpenAI if you picked it for Live. Nothing is recorded when you're not holding the shortcut or in Live mode.

**Updates.** The GitHub version asks GitHub once a day whether there's a newer release (no personal data goes with it). The Microsoft Store version is updated by the Store and doesn't check by itself.

**Your license.** If you buy EarthGlide, Dodo Payments, our payment provider, handles the purchase under [its own privacy policy](https://dodopayments.com/privacy-policy) and emails you a license key. When you paste the key into EarthGlide, the app sends it to Dodo Payments to check it, along with the name "EarthGlide for Windows". After that, about once a day, it sends the key and its activation ID to confirm it's still valid. Nothing about your screen, tasks or PC goes with it. The key is kept in Windows Credential Manager. This is the same for the Microsoft Store version. Until you paste a key, for example during your free tasks, nothing is sent to Dodo Payments.

**Links you open.** Settings has links to the provider sites where you get a key. They open in your browser.

## Anonymous usage stats

So we know how many people use EarthGlide and whether it works for them, the app sends a few anonymous events to PostHog, our analytics service:

- that the app was opened (and whether it was the first time),
- that a task finished: its mode (Act, Teach or Preview), which AI service did it (for example "gemini"), whether it worked, and how many seconds it took,
- that a Live session started or ended, and how many minutes it lasted.

Each event carries the app version, whether it's the Store version, and whether you're on Windows 10 or 11. It's tied to a random ID made on your PC, not to you, your account or your computer's name. **It never includes** what you asked, typed or said, anything on your screen, window or app names, file names, keys, or your location (location lookup from the IP address is turned off).

To stop it, turn off **Share Anonymous Usage Stats** in Settings › Privacy. Nothing is sent after that.

## What stays on your PC

- **API keys and your license key** are kept in Windows Credential Manager, under your Windows account.
- **Settings, memory and logs** live in `%USERPROFILE%\.earthglide`: what you asked and the steps it took, so you can look back in History. Screenshots aren't saved. You can delete that folder at any time, and the **Reset** button next to Memory in Settings forgets what it remembered about you.
- **Copy a Report** (Settings › Help) puts a short report on your clipboard for you to send if you want help. It has no keys, screenshots or anything you typed.

## Other apps on your PC

If you turn on the MCP server, other AI tools on **your own PC** can use EarthGlide. Over HTTP it listens only on your computer (127.0.0.1), needs a secret token, and refuses requests from web pages.

## Children

EarthGlide isn't aimed at children, and Talvioh doesn't collect personal information from anyone, of any age.

## Changes and questions

If this changes, this page is updated along with the date at the top. Questions, or want something removed? Write through the [Talvioh contact page](https://talvioh.vercel.app/contact).
