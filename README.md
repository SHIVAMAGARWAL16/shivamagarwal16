# Dr. Shivam Agarwal: portfolio

A one-page portfolio that explains my research on floods and heavy rain through six experiments anyone can try, from a child to a senior professor.

**Live site:** `https://YOUR-USERNAME.github.io` (replace `YOUR-USERNAME` with the GitHub username once the site is online)

I am a water resources engineer and a Postdoctoral Fellow at Sungkyunkwan University (SKKU), South Korea. I study floods and heavy rain, and I teach computers to predict them.

## The six experiments

Each experiment is a small, simplified version of real work. You change one thing and watch what happens.

| Question on the page | What you do | The real work behind it |
|---|---|---|
| Can a computer learn a river? | Make the storm bigger or smaller, and choose what the computer can see | Ph.D. on flood forecasting with neural networks, Tar River Basin, USA |
| How much rain fell where nobody measured it? | Tap the map to add rain gauges and watch the map improve | Rainfall mapping across six states of northeast India |
| Is a once-in-100-years storm still that rare? | Make heavy rain lighter or heavier and see how often the storm returns | Shifting rainfall extremes at 12 stations in northeast India |
| Why does a dam need a weather forecast? | Set the hours of warning and see the flood reaching the town shrink | SKKU project on machine-learning weather forecasts for dam operations |
| What does a sharper rainfall map show? | Drag a handle between a 10 km map and a 1 km map of one storm | Daily rainfall maps at about 1 km for Korea |
| How do you calm rushing water? | Change the speed of the water and see how much energy a jump removes | Laboratory tests of two screens with holes |

The rivers, rain and lakes in the experiments are invented. The ideas are real, and each experiment says which work it comes from.

## What else is on the page

| Section | What it holds |
|---|---|
| About | A short introduction, and five numbers with where each one comes from |
| Journey | One line for each post and degree, from 2010 to now |
| Papers | Eight journal articles, one book chapter and one conference paper, each with a plain-words line on what we found |
| CV | Work experience, education, teaching, skills and activities, folded into five parts that open on a click |
| Contact | Email, Google Scholar, ORCID and LinkedIn |

## How it is built

- **One file.** The whole site is `index.html`: the text, styles, scripts, fonts and photo are all inside it.
- **No framework and no build step.** It is plain HTML, CSS and JavaScript.
- **Nothing loaded from other sites.** No trackers, no cookies, no analytics. The only outside addresses are the links you click (DOI, Google Scholar, ORCID, LinkedIn).
- **Works offline.** Download `index.html`, double-click it, and everything runs.
- **Light and dark.** The page follows the visitor's device setting.
- **Keyboard friendly.** Every slider and button works without a mouse.
- **Prints as a CV.** On the live site, "Save this page as a PDF" opens every part of the CV and prints a clean copy.

It was tested in Chrome's engine at phone, tablet and computer widths. It has not yet been checked in Safari or Firefox.

## How each experiment works

For readers who want the details. All of this code is at the bottom of `index.html`, in numbered sections.

| Experiment | What runs in the browser |
|---|---|
| River | An invented river made of three linked stores, each holding water for about 3 hours. A neural network with one hidden layer of 6 units (tanh) trains for 600 passes with the Adam method on three practice floods. It then forecasts the downstream flow 6 hours ahead for a flood it has not seen. It sees either the upstream flow alone, or the upstream flow plus the water stored in the river. |
| Rain gauges | A hidden "real" rainfall field. The map is drawn from the gauge readings alone by simple kriging with a Matérn 3/2 covariance (range 60 map units). The error shown is the average absolute difference from the real field, as a share of the average rainfall. "Add a gauge for me" places a gauge where the map is most wrong. |
| Rare storm | Yearly maximum rainfall follows a Gumbel distribution (location 100 mm, scale 30 mm), so the 100-year storm is about 238 mm. The slider scales every extreme by the same percentage, and the page works out how often 238 mm is now exceeded. |
| Dam | An invented lake that starts at 10 units out of 12, with a minimum of 2. Once the warning arrives, the dam releases at the rate that is safe for the town. If the lake fills, the rest of the flood has to pass. |
| Sharper map | One invented storm drawn on a 100 by 60 grid, and the same storm averaged into 10 by 6 squares. |
| Rushing water | The textbook result for a hydraulic jump in a flat, rectangular channel. Depth ratio: `r = (sqrt(1 + 8 F^2) - 1) / 2`. Share of energy removed: `(r - 1)^3 / (4 r) / (1 + F^2 / 2)`. The Froude number `F` runs from 3.2 to 19.4, the range tested in the paper. |

## See it on your own computer

1. Download `index.html`.
2. Double-click it. It opens in your web browser.

Nothing needs to be installed.

## Put it online for free with GitHub Pages

1. Sign in at github.com.
2. Click the **+** at the top right, then **New repository**.
3. Name it `YOUR-USERNAME.github.io`, using your own username.
4. Select **Public** and click **Create repository**.
5. Click **uploading an existing file**.
6. Drag in `index.html` and `README.md`, then click **Commit changes**.
7. Wait about two minutes, then open `https://YOUR-USERNAME.github.io`.

If the page does not appear, open **Settings**, then **Pages**, choose **Deploy from a branch**, pick **main** and **/ (root)**, and click **Save**.

## Change something later

Open `index.html` in any text editor, or click the pencil icon on GitHub.

| To change | Look for |
|---|---|
| Any sentence | Search for the sentence itself and edit it in place |
| A paper | The list that starts with `<ol class="pubs">` |
| A post or degree | The list that starts with `<ol class="gauge">` |
| CV details | The section that starts with `id="cv"` |
| The "Last updated" date | Search for `Last updated` near the end of the file |
| The photo | The tag that starts with `<img class="me"`. The picture is stored as a long line of text, so replacing it needs a tool that converts a JPEG to base64. |

Save the file and upload it again. The site updates in a minute or two.

## Papers behind the experiments

1. Agarwal, S., Debbarma, N., Roy, P., Choudhury, P. (2025). Non-stationarity of extreme rainfalls and its impact assessment in the northeastern part of India. *Water Policy*, 27(3), 275–300. https://doi.org/10.2166/wp.2025.198
2. Agarwal, S., Mukherjee, D., Debbarma, N. (2023). Determination of annual rainfall in north-east India using deterministic, geospatial, and machine learning techniques. *Water Policy*, 25(12), 1113–1124. https://doi.org/10.2166/wp.2023.078
3. Agarwal, S., Mukherjee, D., Debbarma, N. (2023). Analysis of extreme annual rainfall in North-Eastern India using machine learning techniques. *AQUA: Water Infrastructure, Ecosystems and Society*, 72(12), 2201–2215. https://doi.org/10.2166/aqua.2023.016
4. Singh, U. K., Gayan, R., Agarwal, S., Roy, P. (2023). Energy dissipation for supercritical flows by using screens in double-wall mode. *ISH Journal of Hydraulic Engineering*, 29(sup1), 132–140. https://doi.org/10.1080/09715010.2023.2187710
5. Agarwal, S., Roy, P., Choudhury, P., Debbarma, N. (2022). Comparative study on stream flow prediction using the GMNN and wavelet-based GMNN. *Journal of Water and Climate Change*, 13(9), 3323–3337. https://doi.org/10.2166/wcc.2022.226
6. Agarwal, S., Choudhury, P., Roy, P., Debbarma, N. (2022). Flood modelling in river system using gamma memory. In *Sustainable Water Resources Management*, Springer, Singapore, pp. 100–109. https://doi.org/10.1007/978-981-16-7535-5_11
7. Agarwal, S., Roy, P. J., Choudhury, P. S., Debbarma, N. (2021). River flow forecasting by comparative analysis of multiple input and multiple output models form using ANN. *H2Open Journal*, 4(1), 413–428. https://doi.org/10.2166/h2oj.2021.122
8. Agarwal, S., Roy, P. J., Choudhury, P., Debbarma, N. (2021). Flood forecasting and flood flow modeling in a river system using ANN. *Water Practice and Technology*, 16(4), 1194–1205. https://doi.org/10.2166/wpt.2021.068
9. Debbarma, N., Choudhury, P., Roy, P., Agarwal, S. (2021). Uncertainty analysis of regional rainfall frequency estimates in Northeast India. *Civil Engineering Journal*, 7(11), 1817–1835. https://doi.org/10.28991/cej-2021-03091762

## Notes

- Citation figures on the page are from Google Scholar, November 2026.
- Phone numbers, home address and referees' contact details are left off on purpose, because the page is public.

## Contact

- Email: shivamgupta.agarwal@gmail.com
- Google Scholar: https://scholar.google.com/citations?user=BEsgmxIAAAAJ
- ORCID: https://orcid.org/0000-0001-7221-1171
- LinkedIn: https://www.linkedin.com/in/shivam-agarwal-06371488/

## Credits and reuse

The text, photo and design belong to Shivam Agarwal. Please ask before reusing them.

The fonts are Barlow and Barlow Condensed, used under the SIL Open Font License 1.1.
