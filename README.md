# LexGuard ID — Content Compliance Self-Check

A lightweight, browser-based self-check tool designed to help content creators quickly review drafts for potential regulatory or platform compliance risks before publishing.

**Live Demo:** `https://<username-kamu>.github.io/lexguard-id/`

## Overview

LexGuard ID runs completely client-side with zero external API calls or backend dependencies. It combines a simple interactive questionnaire with basic local pattern matching to flag potential issues related to Indonesian digital content standards (such as advertising transparency, consumer protection, personal data privacy, and online safety).

## Features

- **Interactive Self-Check Questionnaire:** Guided yes/no/unsure prompts covering paid promotions, overclaims, third-party personal data, sensitive accusations, and prohibited content.
- **Optional Caption / Script Scanner:** Lightweight, local JavaScript regex checks for common red-flag phrases and exposed contact details (e.g., phone numbers or 16-digit ID formats).
- **Real-Time Risk Indicator:** Instantly calculates a preliminary risk indicator and provides actionable suggestions alongside relevant regulatory references.
- **One-Click Summary Copy:** Easily copy the check summary to your clipboard for notes, team reviews, or content briefs.
- **Privacy-First & Zero Setup:** Pure HTML, CSS, and vanilla JavaScript—nothing you type is ever sent to a server.

## Usage

1. Open the [Live Demo](https://<username-kamu>.github.io/lexguard-id/) (or open `index.html` directly in any modern browser).
2. Answer the quick self-check questions based on your content (video, visual, or text).
3. *(Optional)* Expand the text checker section and paste your caption or script to run basic keyword and number pattern checks.
4. Review the preliminary findings and suggestions, or click **Salin Ringkasan** to copy the report.

## Disclaimer

This tool provides a preliminary self-check based on user inputs and basic keyword patterns. It does not constitute official legal advice, a formal compliance audit, or a guarantee against platform moderation 
