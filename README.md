<div align="center">

<img src="docs/screenshot.png" alt="Git Courier: the first level, explaining how code moves between your machine and origin" width="880">

# Git Courier

**Learn how SSH and HTTPS deliver your code, by playing.**

You've just been hired at GitShip Inc., where code travels between developers and servers
all day. Learn the delivery routes over 12 short levels, and finally understand what
happens when you `git push`.

![12 levels](https://img.shields.io/badge/levels-12-9c82e6?style=flat-square)
![Runs in the browser](https://img.shields.io/badge/runs%20in-the%20browser-6e8ff0?style=flat-square)
![No dependencies](https://img.shields.io/badge/dependencies-none-3fbf86?style=flat-square)

### [Play it now →](https://arnlaugsson.github.io/git-protocols-game/)

</div>

---

## What you'll learn

- Why Git needs protocols at all, and what `origin` means
- How SSH keys prove who you are without your private key leaving your machine
- Why it's safe to send a token over HTTPS
- When to use SSH and when to use HTTPS, including for CI/CD behind a firewall
- What `gh auth login` does under the hood

## The levels

| | Level | Kind |
| --- | --- | --- |
| 1 | Why do you need to know this? | Story |
| 2 | Welcome, Code Courier! | Story |
| 3 | SSH route: your personal lock and key | Interactive |
| 4 | SSH basics | Quiz |
| 5 | HTTPS route: the password lane | Story |
| 6 | HTTPS basics | Quiz |
| 7 | Sort it out! | Sorting game |
| 8 | Spot the protocol | Challenge |
| 9 | Real world decision | Quiz |
| 10 | Bonus: the GitHub CLI | Story |
| 11 | GitHub CLI | Quiz |
| 12 | Final challenge: pick the right tool | Quiz |

Your level and score are saved in your browser, so you can pick up where you left off.

## Run it locally

The whole game is one HTML file, with no build step:

```sh
git clone https://github.com/arnlaugsson/git-protocols-game.git
open git-protocols-game/index.html
```

Every push to `main` updates the live site on GitHub Pages.

## License

[MIT](LICENSE)
