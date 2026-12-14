# Cardiff guide walkthrough

## Follow a visitor

1. Open Attractions. With all categories selected, the page shows six places.
2. Select Museum. National Museum Cardiff and St Fagans should remain. Type St Fagans to narrow the results to one.
3. Open the details and add St Fagans to Favourites. Refresh the page, open Favourites and remove it. Check the total after each step.
4. Open Contact. Submit an empty form and check which field receives focus. Enter a name, a valid email address and an enquiry, then check the confirmation.

## Where to look in the code

| Question | File | What to look for |
| --- | --- | --- |
| Where does the museum description come from? | js/places.js | Each attraction has a name, category, area, visitor link and photo description. |
| How does typing change the results? | js/script.js | The input event calls renderPlaces. A card appears when it matches both the search text and the selected category. |
| Why does a favourite survive a refresh? | js/script.js | The browser stores attraction IDs in localStorage. The page reads them back when it opens. |
| How does a keyboard user open details? | attractions.html and js/script.js | A standard button opens the panel. Its aria-expanded value follows the panel state. |
| Why do the cards move into columns? | css/style.css | The grid changes at 42rem and 64rem. Resize the window to see both changes. |
| Who took each photograph? | about.html | The credits link to each original photograph and its licence. |

## Evidence for the marking criteria

| Criterion | Weight | What to demonstrate |
| --- | --- | --- |
| Technical implementation | 30% | Search and filter together, save and remove a place, then validate an enquiry. |
| Responsive design | 15% | Compare the listing on a phone, tablet and desktop. |
| Accessibility and user experience | 10% | Use the keyboard, explain the photo descriptions and discuss the audit results. |
| Web design best practices | 10% | Show how the pages share the stylesheet, attraction data and card logic. |
| SEO, analytics and deployment | 5% | Show a page title, its description, the local detail-open count and your repository or deployed site. |
| Individual video presentation | 20% | Explain a visitor journey and trace one action to the code. |
| Delivery and professionalism | 10% | Keep the browser and code legible. Rehearse switching between them. |

## Nine-minute recording

| Time | Demonstration |
| --- | --- |
| 0:00-1:00 | Introduce Cardiff, the intended visitor and the home page. |
| 1:00-3:00 | Follow the St Fagans search and favourites journey. |
| 3:00-4:30 | Show the attraction data and explain how one button updates the page. |
| 4:30-5:30 | Show the form with an invalid email, then correct it. |
| 5:30-7:00 | Resize the listing and demonstrate keyboard navigation. |
| 7:00-8:30 | Discuss the audit, the photo credits and a change you can explain from your own work. |
| 8:30-9:00 | Summarise what you learned and show the project repository. |
