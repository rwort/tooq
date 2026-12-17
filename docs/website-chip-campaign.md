# Chip campaign: what the website has to do

Handoff for the tooq.ai website, written 2026-12-17 when the backend built the chip
campaign. The contract is [`docs/api.md`](api.md), "GET /api/public/chip-reservations/:code";
this file says what to build and where the traps are. When the two disagree, `api.md`
wins and the backend team wants to know.

## 1. What it is

Clinics Tooq works with implant a microchip for free. The owner reserves one in the app and
gets a QR code. At the clinic, staff scan it with a **phone camera**, which opens:

```
https://tooq.ai/chip/?code=q3T0c2h5V0x1Y2tlblRva2VuRXhhbXBs
```

The page shows the pet's photo and details, so staff can check that the animal in front of
them is the one on the reservation.

Build **one page**: `chip/index.html`, next to `register/index.html`. The site is static
(GitHub Pages), so the code comes in the query string and the folder name must be `chip`.
The address is already in the QR codes the backend makes: do not change it.

**Publish this page before the app releases the feature.** Until then every QR code opens a
404.

## 2. The call

```js
const API_BASE = "https://d18iikljzzylqe.cloudfront.net"; // the same as register/index.html
const code = new URLSearchParams(location.search).get("code");
const res = await fetch(`${API_BASE}/api/public/chip-reservations/${encodeURIComponent(code)}`);
```

No login and no headers. Loading the page changes nothing: it can be opened any number of
times, and nothing is marked as used.

`200 OK`:

```json
{
  "reservation": { "id": 80, "reservedAt": "2026-12-17T10:00:00.000Z" },
  "clinic": {
    "id": 5, "nameAr": "عيادة السالمية البيطرية", "nameEn": "Salmiya Vet Clinic", "logoUrl": null,
    "address": "Baghdad St, Block 10, Salmiya", "workingHours": "Sat to Thu: 9am - 9pm\nFri: closed",
    "lat": 29.34, "lng": 48.08
  },
  "pet": {
    "id": 20, "name": "Rex", "species": "dog", "breed": "Saluki", "gender": "male", "color": "Brown",
    "dateOfBirth": "2023-05-01", "dateOfBirthApproximate": false, "weightKg": 12.5, "neutered": true,
    "microchipNumber": null, "photoUrl": "https://.../media/users/7/pet_photo/1a2b.jpg"
  },
  "owner": { "name": "Ward" }
}
```

Fields that can be `null`: `clinic.logoUrl`, `owner.name`, and in `pet`: `breed`, `color`,
`dateOfBirth`, `weightKg`, `neutered`, `microchipNumber`, `photoUrl`.

## 3. What the page shows

It is read on a phone, standing at a reception desk. Most important first:

1. **"Valid reservation"** in green with a check mark.
2. **The pet's photo, large**, and its name. A placeholder when there is no photo.
3. **A warning when `microchipNumber` is not null**: "The owner entered a microchip number:
   900123... Check for an existing chip first."
4. **The clinic the reservation is for**, clearly, because staff must see when it was made
   at another clinic. The page cannot know which clinic is scanning.
5. **Details**, skipping every null:

| Label | From | Notes |
|---|---|---|
| Species | `species` | `dog`, `cat`, `bird`, `rabbit`, `hamster`, `fish`, `reptile` have a translation; anything else is the owner's own word, show it as it is |
| Breed, Colour | `breed`, `color` | |
| Gender | `gender` | `male`, `female`; hide `unknown` |
| Age | `dateOfBirth` | work out years and months; with `dateOfBirthApproximate` write "about 3 years" and not the date |
| Weight | `weightKg` | kg |
| Neutered | `neutered` | yes / no; hide null |
| Owner | `owner.name` | |
| Pet ID, Reservation no., Reserved on | `pet.id`, `reservation.id`, `reservation.reservedAt` | small, at the bottom |

Show **Arabic and English**: follow the phone's language (`navigator.language` starts with
`ar`), with a switch, and `dir="rtl"` for Arabic. `clinic.nameAr` / `nameEn` follow it;
the address and the pet's own words are shown as they are.

## 4. The other states

| State | When | Show |
|---|---|---|
| Loading | the call is running | a spinner or skeleton |
| No code | `code` is missing | "Scan the QR code from the Tooq app" |
| **Not valid** | `404` or `400` | red: "This QR code is not valid. Ask the owner to open the reservation in the Tooq app and scan again" |
| Could not check | no connection, or any other status | neutral: "Could not check the code. Try again", with a retry button |

Keep the last two apart. A network problem must never read as "not valid", or a clinic
turns away a real reservation.

## 5. Traps

- **Put every value on the page with `textContent`**, never `innerHTML`. Pet names, breeds
  and colours are typed by users. Set the photo with `img.src` and fill `alt`.
- **The link is private to the pet's people and the clinic.** Add
  `<meta name="robots" content="noindex" />` and
  `<meta name="referrer" content="no-referrer" />`, keep the page out of the sitemap and
  the menu, and send no analytics event that includes the full address.
- **Do not say the pet "has been chipped"** or add a "mark as done" button: the backend
  records the reservation only.
- **No buttons the API cannot serve**: it returns no phone number and no email on purpose.
- The clinic does not need the app: leave out the app-install banner
  (`apple-itunes-app`) that the other pages have.
- Reuse `../assets/site.css` and the header, footer and fonts of `register/index.html`.

## 6. Testing

The page reads the **live** API, so a QR code from a dev server answers "not valid" on
tooq.ai. To test before the release, run the site locally, point `API_BASE` at the dev
API, and open `/chip/?code=<the code in qrUrl>` with a reservation made there. Put
`API_BASE` back before publishing.

## 7. Checklist for the website agent

Report each item as done, already correct, or not possible (with the reason):

- [ ] `chip/index.html` answers at `https://tooq.ai/chip/?code=...`.
- [ ] Valid reservation: photo, name, clinic, details, nulls skipped.
- [ ] Microchip warning when the pet already has a number.
- [ ] Loading, no code, not valid, and could-not-check states, the last with retry.
- [ ] Arabic and English, right-to-left checked.
- [ ] `textContent` everywhere; `noindex` and `no-referrer` in the head.
- [ ] Checked on a phone: scanned a real code with an iPhone and an Android camera.
