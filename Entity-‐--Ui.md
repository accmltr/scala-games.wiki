The `Ui` type is inherited by all UI elements in the engine, and comes with some basic features to make creating UIs easy.

## Properties

- `dropdownFocusMode: DropdownFocusMode` - An enum value property that specifies how many `Dropdown` entities may be focused inside this entities children at any point in time. There are 3 modes currently: `emediateChildren`, `allChildren` and `none`. `emediateChildren` means only one dropdown can be opened in this entities emediate children, so if a user has one dropdown open and they open another one, the first one will automatically be closed.