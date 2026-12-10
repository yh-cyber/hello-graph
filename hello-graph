"""Write text on your GitHub contribution graph with backdated commits.

Usage:
    python hello_graph.py --year 2025                    # preview only
    python hello_graph.py --year 2025 --build            # create ./hello-graph repo
    python hello_graph.py --year 2025 --text "HELLO :D" --build

Then create an EMPTY repo on GitHub and push:
    cd hello-graph
    git remote add origin https://github.com/<you>/hello-graph.git
    git push -u origin main
"""

import argparse
import datetime as dt
import os
import subprocess
import sys

# 7-row font (one row per weekday, Sun..Sat), '#' = lit pixel.
# Uppercase and digits are 5 wide; lowercase is mostly 4 wide so longer text fits.
FONT = {
    "A": [".###.", "#...#", "#...#", "#####", "#...#", "#...#", "#...#"],
    "B": ["####.", "#...#", "#...#", "####.", "#...#", "#...#", "####."],
    "C": [".###.", "#...#", "#....", "#....", "#....", "#...#", ".###."],
    "D": ["####.", "#...#", "#...#", "#...#", "#...#", "#...#", "####."],
    "E": ["#####", "#....", "#....", "####.", "#....", "#....", "#####"],
    "F": ["#####", "#....", "#....", "####.", "#....", "#....", "#...."],
    "G": [".###.", "#...#", "#....", "#.###", "#...#", "#...#", ".###."],
    "H": ["#...#", "#...#", "#...#", "#####", "#...#", "#...#", "#...#"],
    "I": ["###", ".#.", ".#.", ".#.", ".#.", ".#.", "###"],
    "J": ["..###", "...#.", "...#.", "...#.", "...#.", "#..#.", ".##.."],
    "K": ["#...#", "#..#.", "#.#..", "##...", "#.#..", "#..#.", "#...#"],
    "L": ["#....", "#....", "#....", "#....", "#....", "#....", "#####"],
    "M": ["#...#", "##.##", "#.#.#", "#.#.#", "#...#", "#...#", "#...#"],
    "N": ["#...#", "##..#", "#.#.#", "#..##", "#...#", "#...#", "#...#"],
    "O": [".###.", "#...#", "#...#", "#...#", "#...#", "#...#", ".###."],
    "P": ["####.", "#...#", "#...#", "####.", "#....", "#....", "#...."],
    "Q": [".###.", "#...#", "#...#", "#...#", "#.#.#", "#..#.", ".##.#"],
    "R": ["####.", "#...#", "#...#", "####.", "#.#..", "#..#.", "#...#"],
    "S": [".####", "#....", "#....", ".###.", "....#", "....#", "####."],
    "T": ["#####", "..#..", "..#..", "..#..", "..#..", "..#..", "..#.."],
    "U": ["#...#", "#...#", "#...#", "#...#", "#...#", "#...#", ".###."],
    "V": ["#...#", "#...#", "#...#", "#...#", "#...#", ".#.#.", "..#.."],
    "W": ["#...#", "#...#", "#...#", "#.#.#", "#.#.#", "##.##", "#...#"],
    "X": ["#...#", "#...#", ".#.#.", "..#..", ".#.#.", "#...#", "#...#"],
    "Y": ["#...#", "#...#", ".#.#.", "..#..", "..#..", "..#..", "..#.."],
    "Z": ["#####", "....#", "...#.", "..#..", ".#...", "#....", "#####"],
    "a": ["....", "....", ".##.", "...#", ".###", "#..#", ".###"],
    "b": ["#...", "#...", "###.", "#..#", "#..#", "#..#", "###."],
    "c": ["....", "....", ".###", "#...", "#...", "#...", ".###"],
    "d": ["...#", "...#", ".###", "#..#", "#..#", "#..#", ".###"],
    "e": ["....", "....", ".##.", "#..#", "####", "#...", ".###"],
    "f": [".##", "#..", "###", "#..", "#..", "#..", "#.."],
    "g": ["....", "....", ".###", "#..#", ".###", "...#", "###."],
    "h": ["#...", "#...", "###.", "#..#", "#..#", "#..#", "#..#"],
    "i": ["#", ".", "#", "#", "#", "#", "#"],
    "j": [".#", "..", ".#", ".#", ".#", ".#", "#."],
    "k": ["#...", "#...", "#..#", "#.#.", "##..", "#.#.", "#..#"],
    "l": ["#.", "#.", "#.", "#.", "#.", "#.", ".#"],
    "m": [".....", ".....", "####.", "#.#.#", "#.#.#", "#.#.#", "#.#.#"],
    "n": ["....", "....", "###.", "#..#", "#..#", "#..#", "#..#"],
    "o": ["....", "....", ".##.", "#..#", "#..#", "#..#", ".##."],
    "p": ["....", "....", "###.", "#..#", "###.", "#...", "#..."],
    "q": ["....", "....", ".###", "#..#", ".###", "...#", "...#"],
    "r": ["...", "...", "#.#", "##.", "#..", "#..", "#.."],
    "s": ["....", "....", ".###", "#...", ".##.", "...#", "###."],
    "t": [".#.", ".#.", "###", ".#.", ".#.", ".#.", "..#"],
    "u": ["....", "....", "#..#", "#..#", "#..#", "#..#", ".###"],
    "v": ["...", "...", "#.#", "#.#", "#.#", "#.#", ".#."],
    "w": [".....", ".....", "#...#", "#...#", "#.#.#", "#.#.#", ".#.#."],
    "x": ["...", "...", "#.#", "#.#", ".#.", "#.#", "#.#"],
    "y": ["....", "....", "#..#", "#..#", ".###", "...#", "###."],
    "z": ["....", "....", "####", "..#.", ".#..", "#...", "####"],
    "0": [".###.", "#...#", "#..##", "#.#.#", "##..#", "#...#", ".###."],
    "1": ["..#..", ".##..", "..#..", "..#..", "..#..", "..#..", ".###."],
    "2": [".###.", "#...#", "....#", "...#.", "..#..", ".#...", "#####"],
    "3": ["####.", "....#", "....#", ".###.", "....#", "....#", "####."],
    "4": ["...#.", "..##.", ".#.#.", "#..#.", "#####", "...#.", "...#."],
    "5": ["#####", "#....", "####.", "....#", "....#", "#...#", ".###."],
    "6": [".###.", "#....", "#....", "####.", "#...#", "#...#", ".###."],
    "7": ["#####", "....#", "...#.", "..#..", ".#...", ".#...", ".#..."],
    "8": [".###.", "#...#", "#...#", ".###.", "#...#", "#...#", ".###."],
    "9": [".###.", "#...#", "#...#", ".####", "....#", "....#", ".###."],
    " ": [".", ".", ".", ".", ".", ".", "."],  # + the gaps = 3 blank columns
    ".": [".", ".", ".", ".", ".", ".", "#"],
    ",": ["..", "..", "..", "..", "..", ".#", "#."],
    "!": ["#", "#", "#", "#", "#", ".", "#"],
    "?": [".###.", "#...#", "....#", "...#.", "..#..", ".....", "..#.."],
    ":": [".", ".", "#", ".", "#", ".", "."],
    ";": ["..", "..", ".#", "..", ".#", "#.", ".."],
    "'": ["#", "#", ".", ".", ".", ".", "."],
    "-": ["...", "...", "...", "###", "...", "...", "..."],
    "_": ["....", "....", "....", "....", "....", "....", "####"],
    "/": ["...#", "...#", "..#.", ".#..", ".#..", "#...", "#..."],
    "(": ["..", ".#", "#.", "#.", "#.", ".#", ".."],
    ")": ["..", "#.", ".#", ".#", ".#", "#.", ".."],
    "<": ["...", "..#", ".#.", "#..", ".#.", "..#", "..."],
    ">": ["...", "#..", ".#.", "..#", ".#.", "#..", "..."],
    "@": [".###.", "#...#", "#.###", "#.#.#", "#.###", "#....", ".###."],
    "#": [".#.#.", ".#.#.", "#####", ".#.#.", "#####", ".#.#.", ".#.#."],
    "+": [".....", "..#..", "..#..", "#####", "..#..", "..#..", "....."],
    "=": ["....", "....", "####", "....", "####", "....", "...."],
    "*": [".....", "#.#.#", ".###.", "#####", ".###.", "#.#.#", "....."],
    "♥": [".....", ".#.#.", "#####", "#####", ".###.", "..#..", "....."],
}
for _ch, _g in FONT.items():  # every glyph: 7 rows, all the same width
    assert len(_g) == 7 and len(set(map(len, _g))) == 1, _ch
WEEKS = 53


def render(text):
    """Return a 7-row list of strings for the text, 1 blank column between glyphs."""
    rows = [""] * 7
    for i, ch in enumerate(text):
        if ch not in FONT:
            ch = ch.upper()  # fall back to the uppercase glyph
        if ch not in FONT:
            sys.exit(f"No glyph for {ch!r}. Available: {''.join(FONT)}")
        for r in range(7):
            rows[r] += ("." if i else "") + FONT[ch][r]
    return rows


def pixel_dates(text, year):
    rows = render(text)
    width = len(rows[0])
    if width > WEEKS - 2:
        sys.exit(f"Text is {width} weeks wide; max is {WEEKS - 2}.")
    jan1 = dt.date(year, 1, 1)
    # GitHub's first column is the week (Sun-Sat) containing Jan 1.
    grid_start = jan1 - dt.timedelta(days=(jan1.weekday() + 1) % 7)
    offset = (WEEKS - width) // 2
    dates = []
    for c in range(width):
        for r in range(7):
            if rows[r][c] == "#":
                d = grid_start + dt.timedelta(weeks=offset + c, days=r)
                if d.year != year:
                    sys.exit(f"Pixel falls outside {year} ({d}); try shorter text.")
                dates.append(d)
    return rows, sorted(dates)


def build(dates, commits_per_day, out_dir, name, email):
    if os.path.exists(out_dir):
        sys.exit(f"{out_dir} already exists; delete it or pick --out.")
    subprocess.run(["git", "init", "-q", "-b", "main", out_dir], check=True)

    stream = []
    n = 0
    for d in dates:
        for k in range(commits_per_day):
            n += 1
            # Noon UTC + k minutes: same calendar day in every timezone near UTC.
            ts = int(dt.datetime(d.year, d.month, d.day, 12, k,
                                 tzinfo=dt.timezone.utc).timestamp())
            msg = f"pixel {d.isoformat()} #{k + 1}\n".encode()
            body = f"{n}\n".encode()
            stream.append(b"commit refs/heads/main\n")
            stream.append(f"author {name} <{email}> {ts} +0000\n".encode())
            stream.append(f"committer {name} <{email}> {ts} +0000\n".encode())
            stream.append(f"data {len(msg)}\n".encode() + msg)
            stream.append(f"M 644 inline pixel.txt\ndata {len(body)}\n".encode() + body + b"\n")

    subprocess.run(["git", "-C", out_dir, "fast-import", "--quiet"],
                   input=b"".join(stream), check=True)
    subprocess.run(["git", "-C", out_dir, "checkout", "-q", "main"], check=True)
    return n


def git_config(key):
    r = subprocess.run(["git", "config", key], capture_output=True, text=True)
    return r.stdout.strip()


def main():
    p = argparse.ArgumentParser(description=__doc__,
                                formatter_class=argparse.RawDescriptionHelpFormatter)
    p.add_argument("--text", default="HELLO")
    p.add_argument("--year", type=int, required=True,
                   help="Pick a year with little/no real activity so the text pops.")
    p.add_argument("--commits", type=int, default=30,
                   help="Commits per lit day (higher = darker green). Default 30.")
    p.add_argument("--out", default="hello-graph")
    p.add_argument("--build", action="store_true", help="Actually create the repo.")
    a = p.parse_args()

    rows, dates = pixel_dates(a.text, a.year)
    print(f"{a.text!r} on {a.year}: {len(dates)} days, first {dates[0]}, last {dates[-1]}\n")
    for label, row in zip(["Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat"], rows):
        print(f"{label} {row.replace('#', '█').replace('.', '·')}")
    if dates[-1] > dt.date.today():
        print(f"\nNote: {sum(d > dt.date.today() for d in dates)} pixels are in the future; "
              "they appear as those days arrive.")

    if not a.build:
        print("\nPreview only. Add --build to create the repo.")
        return

    name, email = git_config("user.name"), git_config("user.email")
    if not email:
        sys.exit("Set git user.email to the email on your GitHub account first.")
    n = build(dates, a.commits, a.out, name, email)
    print(f"\nCreated {a.out}/ with {n} commits as {name} <{email}>.")
    print("That email must be verified on your GitHub account for the graph to count them.")


if __name__ == "__main__":
    main()
