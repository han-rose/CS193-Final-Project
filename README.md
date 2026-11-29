# CS193 Final Project

A browser-based hub of local two-player mini-games (**Tic-Tac-Toe**, **Connect 4**, and **Boxes**) built for playing together in person on a single screen and keyboard.

## The Problem

I want to create a website that me and my friends can play a couple different games on together. Not all of my friends can just hop onto a Steam game or anything at the drop of a hat, but we do hang out in person a lot together. I think it could be fun to play together like a multiplayer game using one keyboard.

## How It Works

<img width="772" height="530" alt="cs193 drawio" src="https://github.com/user-attachments/assets/02920e73-32b4-4f18-8cf2-7d9c04b8c15c" />

Players start on the main hub `index.html`, choose one of the available games (**Tic-Tac-Toe**, **Connect 4**, or **Boxes**), play rounds with a built-in reset button to start fresh without reloading the page, and use the navigation link to return to the game hub.

## Tech Stack

- **Language:** JavaScript / HTML / CSS
- **Libraries** None
- **External tools:** Git / Github / Github Pages
- **Data Storage** None

## Setup & Usage

## Prerequisites
- A modern web browser (Firefox, Chrome, Safari, etc.)
- **Git** (only IF you are cloning the repository locally!)

## Steps to Run
1. After cloning the repository, click on the settings button in the upper right corner.

<img width="939" height="478" alt="Screenshot 2026-11-29 042948" src="https://github.com/user-attachments/assets/af681610-bd4b-4e00-89a7-72fc0b4bb4ef" />

2. Once there, find the **pages** button on the left-hand side under **Code, Planning, and Automation**.

<img width="945" height="485" alt="Screenshot 2026-11-29 043004" src="https://github.com/user-attachments/assets/f14328f6-0715-4146-b37c-30afa821f54e" />

3. Now you want to look under the **Branch** heading and click **None**. A small list should pop up, you want to click **main**.

<img width="939" height="490" alt="Screenshot 2026-11-29 043025" src="https://github.com/user-attachments/assets/78a95263-9c05-46f3-af62-34e726143aa2" />

Once you click **main**, **/root** will automatically show up for you! All you have to do is click *save* and wait a minute or so.

<img width="944" height="492" alt="Screenshot 2026-11-29 043036" src="https://github.com/user-attachments/assets/a4799c24-ead6-40af-8d6d-ff4d52e29930" />

4. You'll know it's working if a blue box at the top of the screen says *GitHub Pages source saved.* Refresh after waiting and you should see a screen like this:

<img width="944" height="494" alt="Screenshot 2026-11-29 043127" src="https://github.com/user-attachments/assets/864c85af-6200-4acc-84e6-bd1ab2ae5e29" />

5. Now all you have to do is click **Visit Site** and you're all set!

<img width="947" height="495" alt="Screenshot 2026-11-29 043143" src="https://github.com/user-attachments/assets/c15de61e-4463-4121-8989-d6b586dce833" />

The site should look like this ^^

## Example Input & Output
1. After loading `index.html`: The page will show a *Welcome!* header. There will be three clickable game links! These links are **tic-tac-toe.html**, **Connect-4.html**, and **Boxes.html**.
2. For this example, you can click on Tic-Tac-Toe (the first image!). Once in the game, it will prompt *player x* to take their first turn. Click on one of the empty white squares to fill it with an *X*.
3. Then it prompts *player o* to take their turn. The game will not allow you to override a square someone else has already chosen, so *player o* must pick an open spot.
4. This cycle continues until one player wins by getting three of their matching marks line up or all nine of the boxes are filled up.
5. Once finished, click **Reset** to play again, or the **Back to games** button to return to `index.html`.

## Demo
a video will go here trust

## Roadmap

- [x] Create a blank website
- [x] Start adding text making different spaces for each game
- [x] Create the base site and layout (index.html)
- [x] Add game links and styling on the home page
- [x] Build and style Tic-Tac-Toe (tic-tac-toe.html)
- [x] Build and style Connect 4 (Connect-4.html)
- [x] Build and finish Boxes (Boxes.html)
- [ ] Record and link the video walkthrough under Demo
- [x] Run a fresh-clone test from the README and verify all links and game states
- [x] (Schedule) Implement custom player names
