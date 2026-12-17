# Music Library System

A lightweight Python library implementing the `Song` class to model individual tracks while maintaining aggregate, library-wide analytics using class attributes and class methods.

## Features

- **Song representation**: Stores each track's `name`, `artist`, and `genre`.
- **Automatic library tracking**: Creating a `Song` automatically updates shared class-level statistics:
  - `Song.count` — total number of `Song` instances created.
  - `Song.genres` — list of unique genres (no duplicates).
  - `Song.artists` — list of unique artists (no duplicates).
  - `Song.genre_count` — dictionary mapping each genre to its song count.
  - `Song.artist_count` — dictionary mapping each artist to their song count.
- **Class methods**:
  - `Song.add_song_to_count()` — increments `count` by 1.
  - `Song.add_to_genres(genre)` — appends `genre` to `genres` if not already present.
  - `Song.add_to_artists(artist)` — appends `artist` to `artists` if not already present.
  - `Song.add_to_genre_count(genre)` — increments `genre_count[genre]` (or sets it to `1`).
  - `Song.add_to_artist_count(artist)` — increments `artist_count[artist]` (or sets it to `1`).

## Project Structure

```text
python-music-library-system-lab/
├── lib/
│   ├── song.py                # Song class implementation
│   └── testing/
│       ├── conftest.py        # pytest formatting hook
│       └── song_test.py       # Unit tests for Song
├── Pipfile                    # Python dependency specification (pytest)
├── pytest.ini                 # pytest configuration (pythonpath = . lib)
└── README.md
```

## Installation

Install dependencies using Pipenv (or `pip` inside a virtual environment):

```bash
pipenv install
pipenv shell
```

Or with `venv` and `pip`:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install pytest
```

## Usage

```python
from lib.song import Song

song_1 = Song("99 Problems", "Jay Z", "Rap")
song_2 = Song("Halo", "Beyonce", "Pop")
song_3 = Song("Out of Touch", "Hall and Oates", "Pop")

print(song_1.name, song_1.artist, song_1.genre)
# 99 Problems Jay Z Rap

print(Song.count)         # 3
print(Song.genres)        # ['Rap', 'Pop']
print(Song.artists)       # ['Jay Z', 'Beyonce', 'Hall and Oates']
print(Song.genre_count)   # {'Rap': 1, 'Pop': 2}
print(Song.artist_count)  # {'Jay Z': 1, 'Beyonce': 1, 'Hall and Oates': 1}
```

## Running Tests

Run the test suite with `pytest`:

```bash
pytest
```

All 6 tests in `lib/testing/song_test.py` verify song instantiation, total count, unique genres, unique artists, genre counts, and artist counts.

## Notes

The lab prompt contains minor typos in attribute/method naming (`artists_count`, `add_to_artists_count`, and `add_to _genres`). The implementation uses `artist_count`, `add_to_artist_count`, and `add_to_genres` to match `lib/testing/song_test.py`.

## License

See [LICENSE.md](LICENSE.md).
