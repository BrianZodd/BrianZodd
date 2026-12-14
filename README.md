<p align="center">
  <img src=".github/animated-profile-banner.svg" alt="Brian Gomez | Software Developer" width="100%">
</p>

# Brian Gomez

I am a developer, and most of what I build started as something I needed in my own life and could not find done the way I wanted it. That means local AI tools, mobile and web apps, and the setup that lets me work on all of them by myself, which is mostly Claude Code and Codex running on a stack of skills, agents and rules that I keep versioned in its own repo. I write all of it up on my website as I go, because I think the best way to show I can build something is to just show the builds.

<p align="left">
  <a href="https://brianzodd.com">
    <img alt="brianzodd.com" title="My website" src="https://img.shields.io/badge/brianzodd.com-Website-7C130D?style=for-the-badge&logo=googlechrome&logoColor=white"/></a>
  <a href="https://github.com/BrianZodd?tab=followers">
    <img alt="followers" title="Follow me on GitHub" src="https://custom-icon-badges.demolab.com/github/followers/BrianZodd?color=236ad3&labelColor=1155ba&style=for-the-badge&logo=person-add&label=Follow&logoColor=white"/></a>
</p>

<p align="left">
  <a href="https://www.youtube.com/@brianzodd?sub_confirmation=1">
    <img alt="YouTube" title="Subscribe on YouTube" src="https://img.shields.io/badge/-FF0000?style=for-the-badge&logo=youtube&logoColor=white"/></a>
  <a href="https://x.com/BrianZodd">
    <img alt="X" title="Follow me on X" src="https://img.shields.io/badge/-000000?style=for-the-badge&logo=x&logoColor=white"/></a>
  <a href="https://www.instagram.com/brianzodd/">
    <img alt="Instagram" title="Follow me on Instagram" src="https://img.shields.io/badge/-E4405F?style=for-the-badge&logo=instagram&logoColor=white"/></a>
  <a href="https://www.threads.com/@brianzodd">
    <img alt="Threads" title="Follow me on Threads" src="https://img.shields.io/badge/-000000?style=for-the-badge&logo=threads&logoColor=white"/></a>
  <a href="https://www.tiktok.com/@brianzodd">
    <img alt="TikTok" title="Follow me on TikTok" src="https://img.shields.io/badge/-000000?style=for-the-badge&logo=tiktok&logoColor=white"/></a>
  <a href="https://www.linkedin.com/in/brian-gomez-b17175288/">
    <img alt="LinkedIn" title="Connect on LinkedIn" src="https://img.shields.io/badge/-0A66C2?style=for-the-badge&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTIwLjQ0NyAyMC40NTJoLTMuNTU0di01LjU2OWMwLTEuMzI4LS4wMjctMy4wMzctMS44NTItMy4wMzctMS44NTMgMC0yLjEzNiAxLjQ0NS0yLjEzNiAyLjkzOXY1LjY2N0g5LjM1MVY5aDMuNDE0djEuNTYxaC4wNDZjLjQ3Ny0uOSAxLjYzNy0xLjg1IDMuMzctMS44NSAzLjYwMSAwIDQuMjY3IDIuMzcgNC4yNjcgNS40NTV2Ni4yODZ6TTUuMzM3IDcuNDMzYy0xLjE0NCAwLTIuMDYzLS45MjYtMi4wNjMtMi4wNjUgMC0xLjEzOC45Mi0yLjA2MyAyLjA2My0yLjA2MyAxLjE0IDAgMi4wNjQuOTI1IDIuMDY0IDIuMDYzIDAgMS4xMzktLjkyNSAyLjA2NS0yLjA2NCAyLjA2NXptMS43ODIgMTMuMDE5SDMuNTU1VjloMy41NjR2MTEuNDUyek0yMi4yMjUgMEgxLjc3MUMuNzkyIDAgMCAuNzc0IDAgMS43Mjl2MjAuNTQyQzAgMjMuMjI3Ljc5MiAyNCAxLjc3MSAyNGgyMC40NTFDMjMuMiAyNCAyNCAyMy4yMjcgMjQgMjIuMjcxVjEuNzI5QzI0IC43NzQgMjMuMiAwIDIyLjIyMiAwaC4wMDN6Ii8%2BPC9zdmc%2B&logoColor=white"/></a>
</p>

<!-- STARS stays parked until the count is non-zero (a zero reads worse than no badge).
  <a href="https://github.com/BrianZodd?tab=repositories&sort=stargazers">
    <img alt="total stars" title="Total stars on GitHub" src="https://custom-icon-badges.demolab.com/github/stars/BrianZodd?color=55960c&style=for-the-badge&labelColor=488207&logo=star"/></a>
-->

---

# What I am working on

Most of these repos are private while I am still building them, so each name links to its own page on [brianzodd.com](https://brianzodd.com/projects/) instead, where I go over what it is, how it is built, screenshots and a dated log of the build.

## AI Systems

* [**Pantheon**](https://brianzodd.com/projects/pantheon/) is an AI harness, the program that sits between a model and my machine. A local model through Ollama or LM Studio, or a cloud model if I give it a key, can read and edit files, run commands, drive a browser, use MCP connectors and hand work off to a crew of agents, and anything with side effects has to get through a permission gate first. It is a Windows desktop app at version 2.0, built as if it will be released but not released.

* [**Nova**](https://brianzodd.com/projects/nova/) is the one configuration every AI tool I use runs on, versioned like code. The repo is the live configuration folder itself, so an edit takes effect right away and git is the only history, and Codex reads the same skills as Claude Code, with a drift check that fails if the two ever disagree. Every other project here gets built through it.

* [**Alfred**](https://brianzodd.com/projects/alfred/) started as a second brain in plain markdown, run by an AI agent that files what I tell it, asks when something is missing and pushes back when something new contradicts what is already there. Since July 2026 it is also an app on top of those same files, covering things like check-ins, habits, training, nutrition, tasks, goals and finance, and the files stay readable in any editor.

* [**Venture**](https://brianzodd.com/projects/venture/) is my AI system for starting and running businesses. Diana, the agent in the workspace, works with the research, templates and records I keep there. It holds long readiness templates for each kind of business, a map of 1,690 tools in 46 sections, and a pipeline where a new project gets staged with its brief and spec and then moved out to its own repo once the real building starts.

## Apps & Platforms

* [**Crucible**](https://usecrucible.app) is a habits and accountability app that gives getting your life together the structure of a video game and the look of Greco-Roman discipline. It runs on a 91-day program of daily trials like sleep, training, reading and meditation, with streaks, XP, levels, achievements and a champion you build up over time. It is React Native with Expo and Supabase, for Android and iOS, and it is still in development.

* [**Avalon**](https://brianzodd.com/projects/avalon/) is a nutrition tracker for people who care what is in their food and not only how much of it they ate. It tracks macros and micronutrients against targets set from your own profile and reads ingredient lists for things like seed oils, added sugar and artificial sweeteners, and its first rule is that it states facts and never verdicts. It is in development and will ship on iOS and Android.

## Tools

* [**Gladius**](https://brianzodd.com/projects/gladius/) is a wallpaper picker for Windows that only exists for a few seconds at a time. I press a hotkey, a translucent strip of my wallpapers drops over the desktop, I pick one with the keyboard and the app closes. It is one Python file using PySide6, it is a from-scratch Windows port of hyprquickpaper from Linux, and it is released as open source under the MIT license, [repo here](https://github.com/BrianZodd/Gladius).

* [**Hammer and Anvil**](https://brianzodd.com/projects/machine-as-code/) are my main desktop and my laptop, each kept as its own repo. They hold the tiling window manager setup with komorebi and YASB, the Windhawk mods, terminal and editor settings, app lists and the scripts that put it all back, so a reinstall costs me an afternoon and not a month.

## Content & Brand

* [**Envoy**](https://brianzodd.com/projects/envoy/) is where my content gets planned, researched and prepared for X, YouTube, Instagram, TikTok and LinkedIn. DaVinci Resolve does the editing and Envoy is everything around it, the media library, the pipelines for downloading reference media, building thumbnails and doing trend research, and the strategy for each account. Its main rule is that photos of me are never retouched or put through image generation.

## Academic Endeavors

* [**Guarded View**](https://github.com/BrianZodd/Guarded_View) is the senior design capstone my team and I completed at Florida Atlantic University. I led the team and built the policy and access decision engine for an app that checks the recipient's surroundings before opening a shared photo.

## What I build with

![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white) ![React](https://img.shields.io/badge/-React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![React Native](https://img.shields.io/badge/-React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Expo](https://img.shields.io/badge/-Expo-000020?style=flat-square&logo=expo&logoColor=white) ![Vite](https://img.shields.io/badge/-Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/-Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Node.js](https://img.shields.io/badge/-Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Supabase](https://img.shields.io/badge/-Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![PowerShell](https://img.shields.io/badge/-PowerShell-5391FE?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjIyIDI2IDcyIDcyIiBmaWxsPSIjZmZmIj48cGF0aCBkPSJNNzcuMTg0LDY1LjQ1NWMtMC4zNzIsMC43NDktMS4xNDQsMS41NzUtMi41MDksMi41MzQgTDM0LjU2Miw5Ni43OThjLTIuMTksMS41OTEtNS4zMzQsMS4wMDEtNy4wMjEtMS4zMTljLTEuNjg3LTIuMzItMS4yOC01LjQ5LDAuOTEtNy4wODJsMzYuMTczLTI2LjE5NHYtMC41MzhMNDEuODk2LDM3LjQ4NyBjLTEuODU0LTEuOTcyLTEuNjYxLTUuMTYxLDAuNDMxLTcuMTI0YzIuMDkyLTEuOTYyLDUuMjktMS45NTQsNy4xNDQsMC4wMThsMjcuMjcxLDI5LjAxMkM3OC4yOSw2MS4wNCw3OC40MDUsNjMuNTM0LDc3LjE4NCw2NS40NTV6ICIvPjxwYXRoIGQ9Ik02My41NSw4N2gyMS42MTNjMi41MTMsMCw0LjU1LDIuMDE1LDQuNTUsNC41IGMwLDIuNDg1LTIuMDM3LDQuNS00LjU1LDQuNUg2My41NUM2MS4wMzcsOTYsNTksOTMuOTg1LDU5LDkxLjVDNTksODkuMDE1LDYxLjAzNyw4Nyw2My41NSw4N3oiLz48L3N2Zz4%3D&logoColor=white) ![Git](https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white) ![Ollama](https://img.shields.io/badge/-Ollama-000000?style=flat-square&logo=ollama&logoColor=white) ![Claude](https://img.shields.io/badge/-Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white) ![OpenAI](https://img.shields.io/badge/-Codex-412991?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9Ii0xNSAtMTUgMTIwIDEyMCIgZmlsbD0iI2ZmZiI%2BPHBhdGggZD0iTTM4LjM1NSAzNi41MnYtOS40MTVjMC0uNzkzLjI5Ny0xLjM4OC45OS0xLjc4NGwxOC45My0xMC45MDJjMi41NzgtMS40ODYgNS42NS0yLjE4IDguODItMi4xOCAxMS44OTQgMCAxOS40MjYgOS4yMTggMTkuNDI2IDE5LjAyOSAwIC42OTQgMCAxLjQ4Ni0uMSAyLjI4TDY2Ljc5OSAyMi4wNWMtMS4xODktLjY5NC0yLjM3OS0uNjk0LTMuNTY4IDBMMzguMzU1IDM2LjUyWm00NC4yMDIgMzYuNjdWNTAuNjk0YzAtMS4zODgtLjU5Ni0yLjM4LTEuNzg1LTMuMDczTDU1Ljg5NyAzMy4xNWw4LjEyNi00LjY1OGMuNjk0LS4zOTYgMS4yODktLjM5NiAxLjk4MiAwbDE4LjkzIDEwLjkwMmM1LjQ1MiAzLjE3MiA5LjExOCA5LjkxIDkuMTE4IDE2LjQ1MiAwIDcuNTMxLTQuNDYgMTQuNDctMTEuNDk2IDE3LjM0NFptLTUwLjA1LTE5LjgyLTguMTI3LTQuNzU3Yy0uNjkzLS4zOTYtLjk5LS45OS0uOTktMS43ODRWMjUuMDI1YzAtMTAuNjA1IDguMTI2LTE4LjYzMyAxOS4xMjctMTguNjMzIDQuMTYzIDAgOC4wMjggMS4zODggMTEuMyAzLjg2NWwtMTkuNTI1IDExLjNjLTEuMTg5LjY5My0xLjc4NCAxLjY4NC0xLjc4NCAzLjA3MnYyOC43NFpNNTAgNjMuNDc4bC0xMS42NDUtNi41NDFWNDMuMDYyTDUwIDM2LjUyMmwxMS42NDUgNi41NHYxMy44NzVMNTAgNjMuNDc3Wm03LjQ4MyAzMC4xMjljLTQuMTYzIDAtOC4wMjgtMS4zODgtMTEuMy0zLjg2NWwxOS41MjUtMTEuM2MxLjE4OS0uNjkzIDEuNzg0LTEuNjg0IDEuNzg0LTMuMDcxVjQ2LjYyOWw4LjIyNiA0Ljc1N2MuNjk0LjM5Ni45OTEuOTkxLjk5MSAxLjc4NHYyMS44MDNjMCAxMC42MDUtOC4yMjYgMTguNjMzLTE5LjIyNiAxOC42MzN2LjAwMVptLTIzLjQ5LTIyLjEwMS0xOC45My0xMC45MDJjLTUuNDUtMy4xNzItOS4xMTctOS45MS05LjExNy0xNi40NTEgMC03LjYzMiA0LjU1OS0xNC40NyAxMS41OTUtMTcuMzQ0djIyLjU5NmMwIDEuMzg4LjU5NSAyLjM3OSAxLjc4NCAzLjA3MmwyNC43NzcgMTQuMzctOC4xMjYgNC42NTljLS42OTQuMzk2LTEuMjg5LjM5Ni0xLjk4MiAwWk0zMi45MDUgODcuNzZjLTExLjIgMC0xOS40MjUtOC40MjUtMTkuNDI1LTE4LjgzIDAtLjc5NC4xLTEuNTg3LjE5OC0yLjM4TDMzLjIgNzcuODVjMS4xODkuNjkzIDIuMzc5LjY5MyAzLjU2OCAwbDI0Ljg3Ni0xNC4zN3Y5LjQxNWMwIC43OTMtLjI5OCAxLjM4OC0uOTkyIDEuNzg0TDQxLjcyNCA4NS41OGMtMi41NzYgMS40ODYtNS42NDkgMi4xOC04LjgyIDIuMThoLjAwMVptMjQuNTc5IDExLjc5M2MxMS45OTIgMCAyMi4wMDEtOC41MjMgMjQuMjgxLTE5LjgyMkM5Mi44NjQgNzYuODU3IDEwMCA2Ni40NTEgMTAwIDU1Ljg0NmMwLTYuOTM3LTIuOTczLTEzLjY3Ni04LjMyNS0xOC41MzMuNDk2LTIuMDgxLjc5My00LjE2My43OTMtNi4yNDMgMC0xNC4xNzItMTEuNDk2LTI0Ljc3Ny0yNC43NzctMjQuNzc3LTIuNjc2IDAtNS4yNTMuMzk2LTcuODMgMS4yODhDNTUuNDAxIDMuMjIxIDQ5LjI1Ny40NDUgNDIuNTE3LjQ0NWMtMTEuOTkyIDAtMjIuMDAxIDguNTIzLTI0LjI4MSAxOS44MjJDNy4xMzYgMjMuMTQgMCAzMy41NDcgMCA0NC4xNTJjMCA2LjkzOCAyLjk3MyAxMy42NzYgOC4zMjUgMTguNTMzLS40OTYgMi4wODEtLjc5MyA0LjE2My0uNzkzIDYuMjQzIDAgMTQuMTcyIDExLjQ5NyAyNC43NzggMjQuNzc3IDI0Ljc3OCAyLjY3NiAwIDUuMjUzLS4zOTcgNy44My0xLjI4OSA0LjQ1OSA0LjM2IDEwLjYwNCA3LjEzNiAxNy4zNDQgNy4xMzZaIi8%2BPC9zdmc%2B&logoColor=white) ![Obsidian](https://img.shields.io/badge/-Obsidian-7C3AED?style=flat-square&logo=obsidian&logoColor=white) ![Cloudflare](https://img.shields.io/badge/-Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
