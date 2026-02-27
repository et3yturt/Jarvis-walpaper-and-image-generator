# Jarvis-walpaper-and-image-generator
Not full version yet. It generates images
README – Jarvis Wallpaper Idea & Image Generator

Overview This application is a Tkinter‑based desktop tool that uses OpenAI models to generate creative wallpaper ideas and convert them into AI‑generated images. The user enters a custom theme or leaves the field blank for random output. The program then creates 1 or 3 text ideas (based on user selection) and generates corresponding wallpaper images, displaying a preview inside the interface.

Features • Simple graphical interface built with Tkinter
• Generates creative wallpaper ideas using an OpenAI chat model
• Converts ideas into high‑resolution images using an image generation model
• Saves all generated images to a local OUTPUTS folder
• Displays previews directly in the app
• Keyboard navigation for browsing images (Left/Right arrow keys)

How It Works

The user enters a theme for the wallpaper.
The user selects whether they want: • Short mode: 1 idea
• Extended mode: 3 ideas
The “enter” button triggers: • A prompt to the OpenAI chat model to create wallpaper ideas • A call to the OpenAI image model to generate images from those ideas
The generated wallpapers are saved as JPEG files in the OUTPUTS directory.
The previews appear in the main window, with option to browse through them.
File/Folder Requirements • An OUTPUTS directory must exist in the same folder as the script
• A valid OpenAI API key must be provided in the client initialization line
• Python dependencies needed: • tkinter (built-in) • openai • Pillow (PIL) • base64 • os

Key Functions • generate_ideas(text, n): Creates n creative wallpaper ideas
• generate_images_from_ideas2(ideas): Generates and saves images for each idea
• process(): Main pipeline for user input → ideas → images → preview
• showImage(index): Displays a specific generated image
• nextImg / prevImg: Keyboard navigation handlers

Usage Instructions

Run the Python script.
Enter text describing a wallpaper theme.
• Or leave blank for random inspiration.
Choose Short or Extended mode.
Click “enter”.
<img width="502" height="827" alt="Στιγμιότυπο οθόνης 2026-02-27 175651" src="https://github.com/user-attachments/assets/2cc9aad4-1d14-4cb8-8f5b-3ff88bb36197" />

View the generated preview.
• Use Left and Right arrow keys to browse.
Notes • The API key in the script must be replaced with your own secure key.
• The current "preview" button does not trigger functionality.
• The Extended mode generates three separate ideas and images.
