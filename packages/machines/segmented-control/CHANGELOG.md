# @zag-js/segmented-control

## 2.0.0-next.5

### Minor Changes

- [#3648](https://github.com/chakra-ui/zag/pull/3648)
  [`067c3ff`](https://github.com/chakra-ui/zag/commit/067c3ff8203c298a3fcfab5eb839cb24f8951714) Thanks
  [@github-actions](https://github.com/apps/github-actions)! - - Add `@zag-js/segmented-control`: pick one option from a
  small set, with an indicator that slides to the selected item. It moves the indicator logic out of
  `@zag-js/radio-group` and is horizontal by default.
  - Render items as buttons with the `radio` role, and the value in one `api.getHiddenInputProps()` input. With
    `required`, an empty submit focuses the first enabled item.
  - Add `Home` and `End`, and `loopFocus` (on by default) to stop arrow keys at the ends. With `readOnly`, arrow keys
    move focus without changing the value.
  - Add `previewOnHover` to move the indicator to the hovered item as a preview. It goes back to the selected item when
    the pointer leaves the control, and the indicator gets `data-hover` while it previews another item.
  - Snap the indicator instead of sliding on first placement, after nothing was selected, on resize, when items are
    added or removed, and when the orientation or direction changes.

### Patch Changes

- Updated dependencies [[`d2eea73`](https://github.com/chakra-ui/zag/commit/d2eea73a92378e76e6202d1464610dc47e3419e5),
  [`ad2ca94`](https://github.com/chakra-ui/zag/commit/ad2ca942d9021d07e0db448b34b2b69fa85b1636),
  [`3193852`](https://github.com/chakra-ui/zag/commit/3193852eb312d15617838f053e37783a5bf194f6),
  [`8459e4e`](https://github.com/chakra-ui/zag/commit/8459e4e1182354d237a4debe8b187ee59eacd83c),
  [`3193852`](https://github.com/chakra-ui/zag/commit/3193852eb312d15617838f053e37783a5bf194f6),
  [`3193852`](https://github.com/chakra-ui/zag/commit/3193852eb312d15617838f053e37783a5bf194f6)]:
  - @zag-js/core@2.0.0-next.5
  - @zag-js/utils@2.0.0-next.5
  - @zag-js/dom-query@2.0.0-next.5
  - @zag-js/types@2.0.0-next.5
  - @zag-js/anatomy@2.0.0-next.5
