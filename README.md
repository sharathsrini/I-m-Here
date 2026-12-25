<p align="center"><img src="assets/banner.svg" width="100%" alt="I'm Here: A map of where fellow students are, with links they share"></p>

> *A learning project from 2016, kept for reference and no longer maintained. Newer work is on [the project map](https://sharathsrini.github.io/map/).*

Sign in with a Udacity account and see where other students are on a map, each pin carrying a link they chose to share. Switch to a list view, refresh, or post your own location and link.

```mermaid
flowchart LR
    L["Login<br/>Udacity session API"] --> H["Hub"]
    H --> M["Map of<br/>student pins"]
    H --> T["List of<br/>students"]
    H --> P["Post your place<br/>geocode + link"]
    M & T -->|tap| W(["Open their link"])
```

| File | What it does |
|---|---|
| `LoginViewController.swift` | Session sign-in and errors |
| `MapViewController.swift`, `TableViewController.swift` | Map and list of student locations |
| `PostViewController.swift` | Geocode an address and post it |
| `NetworkRequests.swift`, `Session.swift` | REST calls and session handling |

Open `I m Here/OnTheMap.xcodeproj` in Xcode and run. Built for the Udacity iOS Developer course.

### Credits

Built for Udacity's iOS Developer course, from its “On the Map” project brief and starter files.

---

<sub>By <a href="https://github.com/sharathsrini">Sharath Srinivasan</a> · more work at <a href="https://sharathsrini.github.io">sharathsrini.github.io</a></sub>
