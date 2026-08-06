NvcTransferApp — Project Structure Reference

A guide to what every file does, so you can find the right place to edit without asking each time. Organized the same way your folder is.

Root

App.tsx The entry point. Wraps the whole app in SafeAreaProvider and NavigationContainer, then renders AppNavigator. You'll almost never edit this file — it just wires the top-level providers together.

src/assets/

Empty for now. This is where image files (logos, illustrations) would go once you add any — nothing references it yet.

src/components/

Every reusable UI piece. If it renders visible UI and gets used in more than one place (or should be reusable even if it's only used once right now), it lives here.

Shared across both screens
Icon.tsx — the ONLY file that imports MaterialIcons directly. Every other component that needs an icon imports Icon from here instead. If you ever swap icon libraries, this is the one file to touch.
PrimaryButton.tsx — the button used everywhere (Create Transfer Request, Add Item, Submit-adjacent styling). Has three visual variants controlled by a variant prop: filled (solid blue), light (light blue), outlined (white with border).
BottomSheetModal.tsx — the shared bottom-sliding modal shell (dim overlay + white rounded sheet). Used by every dropdown/date picker as their popup container — it only provides the frame, not the content inside.
RevealOnComplete.tsx — generic fade+slide-in wrapper. Used to show the "Add Item" button only once the form validates. Not specific to that button — reusable for any future "reveal once ready" UI.
Empty Request screen only
AppHeader.tsx — the "PROD" badge + breadcrumb trail ("Prod › Inventory Transfer Request"). Currently commented out on the Create Request screen per your instruction, but still active on Empty Request.
SearchInput.tsx — the toolbar's search bar.
FilterTabs.tsx — the All / RM-PM / FG segmented control.
DropdownPill.tsx — the toolbar's "In Progress" and "Post Date → Due Date" display-only pills (no real filtering logic yet — visual only).
CircularIconButton.tsx — the three round icon buttons (add, document, refresh) above the table.
RequestTableHeader.tsx — the ID / TYPE / LINE / ... column header row on the Empty Request screen's table.
EmptyStateIllustration.tsx — the circular icon graphic shown when there are no requests.
EmptyStateCard.tsx — composes EmptyStateIllustration + message + PrimaryButton into the empty-state content block.
Create Request screen only
CreateRequestHeader.tsx — the blue "Making Inventory Transfer Request..." banner at the top of the form.
FormPillShell.tsx — the shared outer container for every form field pill (border, height, radius, white background). Doesn't know or care what's inside it.
FormLabelChip.tsx — the shared colored badge ("TYPE", "LINE", "DATE", etc.) that sits inside a FormPillShell. Fixed size, one definition reused by every field.
FormPillDropdown.tsx — a select field (Type, Line, Shift, From WH, To WH). Composes FormPillShell + FormLabelChip + a value display + a BottomSheetModal containing the option list.
FormDateRangePill.tsx — the combined Post Date → Due Date field. Same shell/chip composition as FormPillDropdown, but opens a calendar grid instead of a list.
RequestInformationForm.tsx — composes all 7 fields (Type, Line, Shift, Date, From WH, To WH, Remark) into the two toolbar-style rows you see on screen. This is where field order and layout live — not validation logic.
ItemsTablePlaceholder.tsx — the No./Item Code/.../Remark table header + "No Data" empty state + the "Add Item" button (revealed via RevealOnComplete once the form validates). Phase 1 scope only — no real item rows yet.
FormActionBar.tsx — the Cancel / Reset / Submit button row at the bottom of the form.
Currently unused (safe to ignore, not deleted)
FloatingActionButton.tsx — superseded by CircularIconButton.
FormDatePicker.tsx — superseded by FormDateRangePill.
FormDropdown.tsx — superseded by FormPillDropdown.
FormField.tsx — superseded by FormPillShell.
InfoCard.tsx — from the very first version of the app, before any real screens existed.
src/constants/

No components live here — just plain data/values that components import from.

colors.ts — every color used anywhere in the app, named by MD3 role (e.g. primary, onPrimaryContainer, outlinePrimary10), not by literal name. Change a color here, it updates everywhere that role is used.
typography.ts — the full MD3 type scale (displayLarge down to labelSmall). Every Text style in the app should spread one of these rather than inventing a new fontSize inline.
spacing.ts — three things: the spacing scale (xs through xxl), the shape/radius scale (small through full), and fixed-height tokens (componentHeight, formPillHeight, formLabelChipWidth, formLabelChipHeight).
elevation.ts — MD3's shadow/elevation levels (level0–level3) as ready-to-spread style objects.
requestFormOptions.ts — the mock dropdown option lists (Type, Line, Shift, Warehouse). This is what you'll eventually replace with real API data — nothing else needs to change when you do, since every field just consumes whatever array this file exports.
src/hooks/

Business logic that isn't tied to any specific piece of UI.

useMockRequestSummary.ts — supplies the mock Due Date/Post Date data on the Empty Request screen.
useCreateRequestForm.ts — owns ALL Create Request form state: current values, validation rules, which errors are currently visible (only for fields the user has touched), and whether the form is complete. CreateRequestScreen and RequestInformationForm never contain validation logic themselves — they just call into this hook. This is the file to edit if you ever change which fields are required, or add a new validation rule.
src/navigation/
AppNavigator.tsx — the stack navigator. Defines the two routes (EmptyRequest, CreateRequest) and which screen component each one renders. Add a new screen here once you build one.
src/screens/

Each file here corresponds to one full page a user can navigate to.

EmptyRequestScreen.tsx — composes the Empty Request page: AppHeader + toolbar row + icon row + table. Mostly layout — the actual pieces are all imported from components/.
CreateRequestScreen.tsx — composes the Create Request page: CreateRequestHeader + RequestInformationForm + ItemsTablePlaceholder + FormActionBar, wired to useCreateRequestForm.
SplitRequestScreen.tsx — empty file, not wired into AppNavigator. Leftover from earlier in the project; not part of any current work.
src/types/

No logic, just TypeScript interfaces/type definitions — these describe the shape of data, and get imported by components/hooks that need to know that shape.

navigation.types.ts — RootStackParamList, the master list of every route and what params (if any) it accepts. Add a route here whenever you add one to AppNavigator.tsx.
request.types.ts — types used by the Empty Request screen's table (TableColumn) and filters (RequestCategoryFilter).
createRequest.types.ts — RequestInformation (the shape of one full Create Request form) and RequestInformationErrors. If you add a new form field, it starts here.
src/utils/

Pure functions — no React, no UI, just data transformation. Safe to reuse anywhere, including outside this app entirely.

dateUtils.ts — formatDisplayDate, converts an ISO date string to a human-readable one. (Currently unused by the Create Request form since that switched to raw ISO display — still used elsewhere if you check.)
calendarUtils.ts — getCalendarMatrix, the pure math that builds a 6-week calendar grid for FormDateRangePill's picker.
Quick "where do I edit this?" lookup
I want to change...	Go to
A color anywhere in the app	constants/colors.ts
Text size/weight anywhere	constants/typography.ts
Spacing, corner roundness, or a fixed component height	constants/spacing.ts
What counts as a "required" field, or add a new validation rule	hooks/useCreateRequestForm.ts
Dropdown option values (Type, Line, Shift, Warehouse lists)	constants/requestFormOptions.ts
Add a new field to the Create Request form	types/createRequest.types.ts → hooks/useCreateRequestForm.ts → components/RequestInformationForm.tsx
Add a new screen	screens/ (new file) → types/navigation.types.ts → navigation/AppNavigator.tsx
The look of every form pill at once	components/FormPillShell.tsx / components/FormLabelChip.tsx
The Empty Request table's header row	components/RequestTableHeader.tsx
The Create Request item table's header row	components/ItemsTablePlaceholder.tsx
