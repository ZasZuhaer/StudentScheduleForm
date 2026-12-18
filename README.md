<div align="center">

# 🗓️ Student Schedule Form

**From AIUB portal to a clean weekly timetable in one run.**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Beautiful Soup](https://img.shields.io/badge/Beautiful_Soup-4B8BBE?style=for-the-badge)
![Requests](https://img.shields.io/badge/Requests-2B5B84?style=for-the-badge)
![PyInstaller](https://img.shields.io/badge/PyInstaller-1F6FEB?style=for-the-badge)

</div>

Student Schedule Form signs in to the AIUB student portal, reads your registered courses with their sections, rooms, days and class times, and builds a weekly timetable page (`SSF.html`) to open in your browser.

## ✨ How it works

1. Asks for your student ID and portal password when it starts. Nothing is saved.
2. Signs in with `requests` and reads the course pages with Beautiful Soup.
3. Works out each class's day, start and end time and room.
4. Writes a calendar-style timetable to `SSF.html`, styled by `cass.css`. Open it in any browser.

## 🚀 Run it

**From source**

```bash
pip install requests beautifulsoup4 lxml
python main.py
```

**On Windows without Python**: run `main.exe`, built with PyInstaller.

## 📝 Notes

- Built in 2023 for the AIUB portal of that time. If the portal's pages have changed, the scraper may need updating.
- `main.py` opens `thesoup.txt` and `courselinksoup.txt` from the folder it runs in. Sample copies are in `testsoups/`.
