# 017 — Wellness timebooking

CSOB renders treatments that are booked in **fixed time slots**, such as wellness and spa treatments. The guest picks a treatment, a variant (for example 45 or 75 minutes), optional add-ons, a date and a time slot.

## What it demonstrates

- Embedding timebooking with `displayMode: 'SHOP'`
- Theming the time slot view with init options and `--csob-*` CSS variables
- Overriding the neutral greys of the product, add-on and time slot buttons with class overrides

## Key configuration

```js
new csob.Controller({
    csobPortalKey: CSOB_PORTAL_KEY,
    displayMode: 'SHOP',
    mainWrapper: '#csob-app',
    templateMainColor: '#2f5d50',
    templateMainFontColor: '#ffffff',
    theme: 'Rounded.V1',
    styleSheetList: ["<link href='wellness.css' rel='stylesheet' />"],
    disableHeightCalc: true
});
```

The styling of the time slot view is in [`wellness.css`](wellness.css).

`CSOB_PORTAL_KEY` comes from `../config.js` (see the [root README](../README.md)).

## Use SHOP, not SCHEDULE

Wellness timebooking runs inside the **SHOP** template. `displayMode: 'SHOP'` gives the same flow as the hosted page `https://v3.onlinebooking.dk/shop/{portal name}`, where the `/shop/` part of the address selects the SHOP template.

`SCHEDULE` is a different template. Use `SHOP` (or `SHOPNOWRAP` / `MODALSHOP`) for the flow shown here.

## The time slot view is a portal setting

Whether the guest sees time slots or the older hourly calendar is decided by the portal, not by the init options. There is no init option or query parameter for it.

In CompuSuite, open the portal's settings, expand the **Schedule** group and set **Schedule display mode** (`ScheduleDisplayMode`):

| Value | View |
| ----- | ---- |
| `0` | TimeGrid — hourly calendar (default) |
| `1` | TimeSlot — time slots, used for wellness |

## What the portal needs

The flow only shows treatments when the portal is set up for timebooking:

- Reg keys: a webshop reg key for SHOP mode (`CSPRODONLINESHOP` or `CSPRODONLINEV3PREM`) and `CSPRODONLINESKEMA` for schedule booking.
- A profile tree with profiles of type **Schedule booking**. A treatment with variants is a Schedule booking profile with **Menu** enabled and one child profile per duration.
- Add-ons are Schedule booking profiles under the treatment, directly or in a Menu profile.
- Each treatment profile has its **Timebook** settings (duration, optional preparation time) and at least one priced article in its cart.
- Therapists are units in one category with **Booking Model = Hour** and **Specify parts** enabled.

Contact CompuSoft for help with the setup.

## Styling the time slot view

Load your stylesheet with the `styleSheetList` init option, not with a `<style>` or `<link>` in the page head. CSOB adds its own stylesheets and the theme stylesheet (for example `Rounded.V1`, which can override `--csob-border-radius-large`) after the page has loaded. A stylesheet in `styleSheetList` is added after them, so its rules win when specificity is equal.

The time slot view uses the same CSS variables as the rest of CSOB:

| Variable | Used for |
| -------- | -------- |
| `--csob-template-main-color` | Step bars, hover on days and time slots, back button |
| `--csob-template-main-font-color` | Text on the coloured elements above |
| `--csob-border-radius-large` | Step bars, product, add-on and time slot buttons |
| `--csob-event-availability-day-background` | Bookable days in the calendar |
| `--csob-event-availability-disabled-color` | Text of days that cannot be booked |
| `--csob-event-availability-disabled-background` | Background of days that cannot be booked |

The two colour variables take **RGB triplets** (for example `47, 93, 80`). `templateMainColor` and `templateMainFontColor` set them for you from hex values.

The neutral greys of the product, add-on and time slot buttons are not variables. Override them with the classes. CSOB scopes its rules under `.csob-schedule-time-slot-container`, so start your selectors with it as well, or they lose on specificity:

| Class | Element |
| ----- | ------- |
| `.csob-schedule-time-slot-container` | The whole time slot view |
| `.csob-schedule-time-slot-select-profile-button-wrapper button` | Treatment variant buttons |
| `.csob-schedule-time-slot-select-addon-button-wrapper button` | Add-on buttons |
| `.time-slots__item` | Time slot buttons |
| `.selected` | The selected button, on any of the buttons above |

CSOB does not guarantee that class names stay the same across versions. Prefer the CSS variables where they cover what you need.

## Container height

As in [`015-shop-mode`](../015-shop-mode/), `disableHeightCalc: true` lets the host page own the height of `#csob-app`.
