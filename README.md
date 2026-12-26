# Homestead

**Plan a homestead before you buy it, build it or plant it.** Homestead is a Windows app that adds up what it will cost, lays your land out in 3D, works out the water and power, and keeps an almanac of what to plant and when. It works offline, and your plans stay in a folder you own.

**[Download Homestead 4.3.0 for Windows (UNFINISHED)](https://github.com/Baryon98/homestead-showcase/releases/tag/v4.3.0)** · by [Baryon98](https://github.com/Baryon98)

![A real 60 acres in 3D, with its buildings, trees, roads and pond](docs/images/layout.webp)

> [!WARNING]
> **Unfinished.** This is an early build for trying out. Things will change, and some will break. Don't rely on its numbers to dig, wire or buy.

The homesteads, prices and budgets in the pictures are invented. The real land in them is public places in Kentucky.

## What it does

### Budgets and costs

Give each idea a low and a high cost, and Homestead adds up what's ahead, area by area. Set a budget for a layout and it counts down as you place buildings, fences, pipe and wire, with a warning when the high end goes over. You can compare layouts by cost, split the work into stages with a price for each, and write down what you really spent.

The calculators cover the bigger questions: a loan payment, how long saving up takes, and whether buying a house or building new costs less over the years. The app has no built-in prices, so every total comes from your own numbers.

| A layout against a $100,000 budget | A loan, and what paying extra saves |
| --- | --- |
| ![Budget box showing a layout over budget by up to $26,348](docs/images/budget.webp) | ![Loan calculator with the monthly payment and what is still owed over the years](docs/images/payments.webp) |

### Your land in 3D

Start from made-up hills, or type the coordinates of real land in Kentucky and get its real ground, aerial photo, roads, creeks, buildings and trees. Place a house, barn, garden or well at true size, walk around at eye level, and see sun and shade on any day. It also marks where there is room to build, what is too steep and where water runs, and can add soil types and flood zones from federal maps.

| Hours of sun in December | Room to build and plant |
| --- | --- |
| ![Hours of sun on the ground in December, with shade from the trees](docs/images/sun.webp) | ![Gentle ground in green, with spots marked for a house, garden and barn](docs/images/land-tells-you.webp) |

### The Almanac

Type a ZIP code to get frost dates and a planting calendar for that place. The plant book has 31 plants with art from old seed catalogs, and 13 of them can be picked up and turned in 3D. There is also a page of 30 native trees, a garden journal, a seed box, a pantry planner and frost alerts.

| The year on one page | A page of the plant book |
| --- | --- |
| ![Calendar of when to start, plant and harvest each crop](docs/images/calendar.webp) | ![Tomato page with a 1904 seed catalog cover](docs/images/tomato.webp) |

![A pumpkin in 3D that you can turn](docs/images/pumpkin.webp)

### Water and power, a bit like SimCity

Draw a pipe or a wire, and what it reaches lights up. The app works out the water pressure at each building, the voltage lost along each wire and the thinnest wire that works. Septic, home network and rain have views too.

| Water pressure at each building | A wire that is too thin for the barn |
| --- | --- |
| ![Water view with the pressure at the house, coop and garden](docs/images/water.webp) | ![Power view with voltage loss on each wire](docs/images/power.webp) |

### Finding land, and running the place

- **Land hunt:** score properties the same way, check eight deal-breakers and compare them side by side.
- **More calculators:** solar and battery size, and how many hens, how big a coop and how much feed.
- **Upkeep:** repeating reminders, project checklists and an emergency binder to print.
- **Planning:** ideas, decisions, questions, a roadmap, a tool list and notes, all linked together.

| Properties, scored | How many hens for 30 eggs a week |
| --- | --- |
| ![Three properties with scores out of 100](docs/images/land-hunt.webp) | ![Flock calculator with the coop drawn from above](docs/images/flock.webp) |

### On your phone

An optional Docker server keeps one copy at home for the Windows app and your phone. It isn't part of this download.

![The login, Home and Layout pages on a phone](docs/images/phone.webp)

## Try it

1. Get `Homestead-Setup-4.3.0.exe` from the [download page](https://github.com/Baryon98/homestead-showcase/releases/tag/v4.3.0). It needs 64-bit Windows 10 or 11 and about 15 MB, and no administrator rights.
2. Windows shows an "unknown publisher" warning, because the installer isn't signed yet. Choose **More info**, then **Run anyway**. The download page lists the file's SHA-256 if you want to check it first.
3. Pick a name and answer the setup questions, or choose **Start blank**.

For real hills, open **Layout**, choose **Real land** and paste `37.8187, -84.7403`. That is Shaker Village, the place in the first picture.

Uninstalling leaves your data alone.

## How it's built

| Part | Made with |
| --- | --- |
| Core | Go. It runs the whole app over HTTP and knows nothing about Windows, so the desktop app and the server share it |
| Window | [Wails 3](https://wails.io) and WebView2, so it needs no bundled browser |
| Interface | Svelte 5 and TypeScript |
| 3D | three.js, with some shaders of its own |
| Server | One Go program in an empty Docker image, with a read-only file system and no added privileges |
| Installer | NSIS |

**Your data is plain files.** Each homestead is a folder of JSON and Markdown, so other programs can read it, and the notes open in Obsidian. A log of changes gives undo, and backups are ordinary .zip files. There is no database, account or telemetry.

**Maps are read in pieces.** Kentucky's laser scans and the Overture map are files far too big to download whole. The app asks for only the byte ranges it needs, and reads the formats in Go: GeoTIFF for terrain, COPC for laser points, and GeoParquet for roads and buildings. Trees are found in the laser points, and in a check against photos, about 9 in 10 of those drawn were real.

**Every outside service is off until you allow it.** Settings lists each one, with what it gets, what it sends and when.

![The list of outside services, each with its own switch](docs/images/services.webp)

**Tests use it like a person.** Each change is installed, opened, used, updated and removed on a Windows machine in GitHub Actions. The server is started in Docker and used from a phone-sized browser.

## What isn't done

- Real terrain, aerial photos and trees work only in Kentucky. Roads, soil and flood zones cover the whole United States.
- Hunting and fishing seasons are only for Kentucky, 2026-27.
- The installer isn't signed, and the app doesn't update itself.
- Editing offline while connected to a server isn't possible yet.
- Ideas for later include live sensor readings and an optional local AI guide.

The numbers are estimates for planning. Have a professional check wiring, wells and septic, and ask the county about floods and building rules.

## Credits

- **Ground, aerial photos and laser scans:** Commonwealth of Kentucky, [KyFromAbove](https://kyfromabove.ky.gov/)
- **Roads, water and buildings:** [Overture Maps Foundation](https://overturemaps.org/), © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), under the ODbL
- **Soil:** USDA Natural Resources Conservation Service. **Flood zones:** FEMA. **Forecasts:** National Weather Service
- **Frost dates:** NOAA 1991-2020 climate normals. **Sun:** National Renewable Energy Laboratory. **Hardiness zones:** USDA 2023 map, by the PRISM Climate Group at Oregon State University
- **ZIP code places:** [GeoNames](https://www.geonames.org/), CC BY 4.0
- **Plant and tree art:** American seed catalogs of 1891 to 1925, *The Vegetable Garden* (1920) and Michaux's *The North American Sylva* (1853), through the [Biodiversity Heritage Library](https://www.biodiversitylibrary.org/)
- **Fonts and open source software:** see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

These organizations didn't make or endorse Homestead.

© 2026 Baryon98. You're welcome to install it and try it. The source code is private.
