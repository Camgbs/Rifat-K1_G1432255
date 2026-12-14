# Accessibility Audit - Discover Cardiff

Module: CPU4104 - Web Development  
Project: Discover Cardiff (Cardiff Field Guide)  
Project version for submission: Chrome-fixed version  
Recorded audit date: 12 December 2026  
Local server: http://127.0.0.1:5500/  
Testing tool: Lighthouse 13.6.0

## 1. Purpose of testing

The purpose of this audit is to check the accessibility and usability of the Cardiff City Guide. Visitors should be able to read the city information, find attractions, use the search and category filters, save favourites and complete the contact form without difficulty.

The audit covers all five website pages. It supports Section 12 of the assessment brief and Learning Outcomes 3 and 4. The brief requires Lighthouse accessibility testing in Google Chrome, before and after screenshots and two examples of accessibility improvements.

## 2. Testing environment

The following settings are taken from the five screenshots captured on 12 December 2026.

| Setting | Recorded details |
| --- | --- |
| Browser | Microsoft Edge InPrivate, as shown in the screenshots |
| Browser engine | Chromium 159.0.0.0 with DevTools |
| Lighthouse version | 13.6.0 |
| Device | Emulated Desktop |
| Session | Single page session |
| Page state | Initial page load |
| Lighthouse throttling | Custom throttling |
| Responsive toolbar dimensions | 1084 x 750 for Home, Attractions, Favourites and Contact; 991 x 750 for About |
| Toolbar display setting | Fit to window; No throttling |
| Browser zoom and Lighthouse audit viewport | Not confirmed |
| Folder version or Git commit at time of testing | Not recorded |
| Date and time zone | 12 December 2026, GMT+0 |

The responsive toolbar dimensions describe the visible browser setup, not necessarily the viewport used internally by Lighthouse. The toolbar and Lighthouse report also show different throttling labels; both are recorded as displayed.

These screenshots show the earlier Chromium-based browser tests. They do not establish that the Chrome-fixed project version was tested. The final version must be checked in Google Chrome to meet the browser requirement in the brief.

## 3. Lighthouse results

### 3.1 Desktop results

All five results were captured on 12 December 2026. Times are in GMT.

| Page | Local URL | Time | Passed audits | Not applicable | Accessibility score (/100) |
| --- | --- | --- | ---: | ---: | --- |
| Home | http://127.0.0.1:5500/index.html | 10:21 pm | 22 | 41 | Not visible |
| Attractions | http://127.0.0.1:5500/attractions.html | 10:20 pm | 24 | 39 | Not visible |
| Favourites | http://127.0.0.1:5500/favourites.html | 10:16 pm | 20 | 43 | Not visible |
| About Cardiff | http://127.0.0.1:5500/about.html | 10:24 pm | 24 | 39 | Not visible |
| Contact | http://127.0.0.1:5500/contact.html | 10:28 pm | 23 | 40 | Not visible |

### 3.2 Mobile results

No mobile Lighthouse screenshots were available for this record. The following table is for the final Google Chrome mobile tests. Enter the measured results after running the Accessibility audit on each page.

| Page | Local URL | Date and time | Passed audits | Not applicable | Accessibility score (/100) |
| --- | --- | --- | --- | --- | --- |
| Home | http://127.0.0.1:5500/index.html | Pending | Pending | Pending | Pending |
| Attractions | http://127.0.0.1:5500/attractions.html | Pending | Pending | Pending | Pending |
| Favourites | http://127.0.0.1:5500/favourites.html | Pending | Pending | Pending | Pending |
| About Cardiff | http://127.0.0.1:5500/about.html | Pending | Pending | Pending | Pending |
| Contact | http://127.0.0.1:5500/contact.html | Pending | Pending | Pending | Pending |

### 3.3 Review of the results

Attractions and About Cardiff each recorded 24 passed audits. Contact recorded 23 and Home recorded 22. Favourites recorded 20 passed audits and showed an empty saved list with a total of zero. The populated favourites list still needs testing.

A non-applicable audit is a check that does not apply to the page. It is not a failed audit. The number of passed audits does not establish the numeric accessibility score. The screenshots show the lower part of each report but not the overall score or the complete list of audit findings. No score of 100 or full accessibility compliance is claimed from these screenshots alone.

### 3.4 Final Google Chrome desktop checks

Open the Chrome-fixed Cardiff folder in Visual Studio Code and run `index.html` with Live Server. Open the local URL in Google Chrome, preferably in an Incognito window without active extensions. Press F12, select Lighthouse, choose Navigation, Desktop and Accessibility, and run the audit. Repeat for all five pages, then repeat using Mobile mode.

Record the folder version, date, browser version, Lighthouse version, device, viewport, zoom, page state, throttling and score for the final tests. Save the complete report and a screenshot showing the page, URL and score. Use the same settings for each before and after comparison.

| Page | Chrome desktop date and time | Passed audits | Not applicable | Score (/100) |
| --- | --- | --- | --- | --- |
| Home | Pending | Pending | Pending | Pending |
| Attractions | Pending | Pending | Pending | Pending |
| Favourites | Pending | Pending | Pending | Pending |
| About Cardiff | Pending | Pending | Pending | Pending |
| Contact | Pending | Pending | Pending | Pending |

## 4. Screenshot evidence

Keep this file and the screenshots in the project's `evidence` folder. The source document contains the five desktop screenshots listed below. The filenames are suggested names for saving the original images separately without changing their contents.

| Page | Source screenshot location | Suggested filename | Visible evidence |
| --- | --- | --- | --- |
| Home | Page 1, top | `home-desktop-edge.png` | Main banner, Cardiff Castle photograph, navigation and 22 passed audits |
| Attractions | Page 1, bottom | `attractions-desktop-edge.png` | Search, category filter, reset button, six places found and 24 passed audits |
| Favourites | Page 2, top | `favourites-desktop-edge.png` | Empty saved list, link to attractions and 20 passed audits |
| About Cardiff | Page 2, bottom | `about-desktop-edge.png` | City information, waterfront photograph and 24 passed audits |
| Contact | Page 3 | `contact-desktop-edge.png` | Visible form labels, required-field instructions and 23 passed audits |

Suggested names for the final Chrome screenshots:

| Page | Desktop | Mobile |
| --- | --- | --- |
| Home | `home-desktop.png` | `home-mobile.png` |
| Attractions | `attractions-desktop.png` | `attractions-mobile.png` |
| Favourites | `favourites-desktop.png` | `favourites-mobile.png` |
| About Cardiff | `about-desktop.png` | `about-mobile.png` |
| Contact | `contact-desktop.png` | `contact-mobile.png` |

For accessibility improvements, save the original and revised reports separately. For example, use `attractions-mobile-before.png` and `attractions-mobile-after.png` if both changes are made on the Attractions page in mobile mode. Use the relevant page name and device mode if testing a different page. The existing Edge screenshots are not a confirmed before or after pair for the Chrome-fixed version.

## 5. Manual accessibility checks

Lighthouse includes items that need manual checking, such as keyboard focus, navigation landmarks and custom control labels. The screenshots do not show completed manual checks. Record the actual results after carrying out the tests below.

| Area | Manual test | Result |
| --- | --- | --- |
| Navigation on all pages | Use Tab, Shift + Tab and Enter. Check the focus order and visible focus indicator. | Pending |
| Home and About Cardiff | Check heading order, meaningful image alternative text and readable link text. | Pending |
| Attractions | Use the search, category filter, reset, details and favourites controls without a mouse. Check that changes in the results can be understood. | Pending |
| Favourites | Test empty and populated lists, remove buttons, saved total and keyboard focus after removal. | Pending |
| Contact | Check the name, email and message labels. Submit empty and invalid fields and check that the feedback is clear. | Pending |
| Colour contrast | Check text, links, buttons and focus indicators against their backgrounds. | Pending |
| All pages at 200% zoom | Check that text remains readable and that important content and controls are not hidden. | Pending |
| Mobile and tablet layouts | Check navigation, spacing, text size and control access at different widths. | Pending |

## 6. Two accessibility improvements

Two actual accessibility improvements are required by the assessment brief. No earlier code, confirmed accessibility changes or before and after test pairs were supplied with the screenshots. The following are suggested areas for testing. Only record a change as completed when the original problem, code edit and retest have been confirmed.

### 6.1 Improvement 1 - Keyboard focus on Attractions

Suggested page: `attractions.html`.

Use the Tab key to move through the search field, category selector, reset button and attraction controls. If a control has an unclear focus indicator, improve it using a suitable `:focus-visible` rule in the project's `style.css`. This would help visitors who use a keyboard instead of a mouse. If the existing focus is already clear, choose another genuine issue.

| Evidence item | Before changes | After changes |
| --- | --- | --- |
| Affected control and visitor impact | To record | To record |
| File, selector and exact code | Original code to record | Revised code to record |
| Screenshot filename, URL, date and time | To record | To record |
| Browser, device, viewport and Lighthouse version | To record | Match baseline and record |
| Accessibility score (/100) | To record | To record |
| Keyboard retest and outstanding issues | To record | To record |

Status: Suggested check only; not a confirmed improvement.

### 6.2 Improvement 2 - Contact form feedback

Suggested page: `contact.html`.

The screenshot shows visible labels for name, email address and message. Test the form with missing or invalid information. Check whether the feedback is understandable and can be associated with the relevant field by a screen reader. If a genuine issue is found, improve the relevant HTML or JavaScript. This may involve clearer error text, a suitable association between a field and its error message, or better focus handling. If feedback is already accessible, investigate another real issue, such as an unclear attraction image description.

| Evidence item | Before changes | After changes |
| --- | --- | --- |
| Affected field and visitor impact | To record | To record |
| File, element and exact code | Original code to record | Revised code to record |
| Screenshot filename, URL, date and time | To record | To record |
| Browser, device, viewport and Lighthouse version | To record | Match baseline and record |
| Accessibility score (/100) | To record | To record |
| Manual retest and outstanding issues | To record | To record |

Status: Suggested check only; not a confirmed improvement.

Keep a copy of the working version before editing. Make one genuine change at a time and repeat the Lighthouse and manual tests using the same settings. If the accessibility score is already 100 and remains unchanged, keep the real scores and explain the improvement demonstrated by the manual tests. Do not introduce faults to create a lower baseline score.

## 7. Assessment brief and rubric coverage

| Requirement | Evidence available | Work still required |
| --- | --- | --- |
| Section 12 - Lighthouse accessibility testing | Five desktop Lighthouse screenshots | Complete Chrome desktop and mobile tests and record scores |
| Section 12 - Two accessibility improvements | Two suggested areas for investigation | Record two actual changes and before and after evidence |
| Criterion 2 - Responsive Web Design (LO3, 15%) | Desktop screenshots showing the page layouts | Test mobile and tablet usability and record results |
| Criterion 3 - Accessibility and UX Principles (LO3, LO4, 10%) | Lighthouse audit counts, visible navigation, page content and form labels | Check keyboard access, alt text, contrast, suitable ARIA and interactive features |
| Criterion 5 - SEO, Analytics, Hosting and Deployment (LO4, 5%) | Existing local Lighthouse reports | Add final Chrome reports and before and after screenshots; document other criterion requirements separately |

This audit supports the accessibility elements of the marking rubric. The remaining criteria, including SEO, analytics, deployment and overall website functionality, require their own evidence. The results alone do not guarantee a particular mark.

## 8. Conclusion

All five Cardiff City Guide pages have existing desktop Lighthouse evidence from 12 December 2026. The results range from 20 to 24 passed audits. The screenshots also show the main navigation, attraction filters, empty favourites list, city information and contact form.



## 9. Sources

- CPU4104 Web Development, Summative Assessment: City Guide Website (June 25 brief), Section 12 and marking criteria 2, 3 and 5.
- Acessibilty evidence dates and time.docx, pages 1-3, Cardiff Lighthouse screenshots captured on 12 December 2026.
