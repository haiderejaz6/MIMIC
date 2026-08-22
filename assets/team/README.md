# Team photos

Headshots for the PI cards in `index.html`, sourced from the SCME faculty
profiles. Filenames are referenced directly by the markup:

- `nouman-aslam-khan.jpg` — Dr. Muhammad Nouman Aslam Khan
- `haider-ejaz.jpg`       — Dr. Haider Ejaz
- `nouman-ahmad.jpg`      — Dr. Nouman Ahmad

To replace one, keep the filename and overwrite it. Conventions:

- Square, 400x400, JPEG ~85-90 quality (each is currently ~25 KB).
- The card renders an 84px circle with `object-fit: cover` and
  `object-position: center top`, so a non-square image still works —
  it crops from the bottom.
- If a file is missing the card falls back to the initials avatar
  automatically, so the page never shows a broken image.
