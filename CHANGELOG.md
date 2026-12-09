# Osysharp.CustomFields — changes

## 4.2.0
- `FormField` holds at most 2,000 rows (`[MaxRows(2000)]`): every form's fields together. The 2,001st is refused with a
  message naming the bound, and every read of the table is bounded, so a page reads them whole without a `Take`.
- Upgrading an app that already holds more than 2,000 field-on-form rows keeps every one of them. Until it is back
  under the bound, putting another field on any form is refused with that message. To make room, take fields off the
  forms they no longer belong on (retiring a field alone keeps its place on its forms).

## 4.0.0
- Which questions a form shows is asked of the form, where the lint gap of 3.0.0 had kept it off:
  - `Answering.ShownFields(…)` → `FieldForm.ShownFields(…)`
- A project moves when it bumps the kit: `use Osysharp.CustomFields@4;`, then the call above.

## 3.0.0
- The fields of the forms are read from `FormField`, where the lint gap of 2.0.0 had kept the read off:
  - `Answering.Questions(…)` → `FormField.Specs(…)`
- A project moves when it bumps the kit: `use Osysharp.CustomFields@3;`, then the call above.

## 2.0.0
- The generic base class `RecordFields<TField, TValue, TRecord>` is `FieldRecords<TField, TValue, TRecord>` (the component
  `RecordFields` keeps its name): `class GuestFields : FieldRecords<GuestField, GuestFieldValue, Guest>`.
- Grouped into classes (`osy restructure`). Calls move:
  - `AnswerProblem(…)` → `Answering.AnswerProblem(…)`
  - `AnswerTo(…)` → `Answering.AnswerTo(…)`
  - `AnswersBySlot(…)` → `Answering.AnswersBySlot(…)`
  - `Checked(…)` → `FieldForm.Checked(…)`
  - `ConditionLine(x)` → `x.ConditionLine()`
  - `ConditionProblem(x, …)` → `x.ConditionProblem(…)`
  - `FieldNameProblem(…)` → `CustomField.NameProblem(…)`
  - `FieldWord(…)` → `CustomField.WordOf(…)`
  - `FillField(field, …)` → `field.Fill(…)`
  - `FormSpecs(…)` → `Answering.Questions(…)`
  - `FreeKey(…)` → `CustomField.FreeKey(…)`
  - `InSlot(…)` → `Answering.InSlot(…)`
  - `IsChoosable(form, …)` → `form.IsChoosable(…)`
  - `KindLine(f, …)` → `f.KindLine(…)`
  - `Normalised(…)` → `Answering.Normalised(…)`
  - `OptionsIn(…)` → `Answering.OptionsIn(…)`
  - `Padded(…)` → `Answering.Padded(…)`
  - `Quoted(…)` → `CustomField.Quoted(…)`
  - `SameAnswer(…)` → `Answering.SameAnswer(…)`
  - `SetField(…)` → `CustomField.SetValue(…)`
  - `ShownAnswer(…)` → `Answering.ShownAnswer(…)`
  - `ShownFields(…)` → `Answering.ShownFields(…)`
  - `SlotProblem(…)` → `Answering.SlotProblem(…)`
  - `SlotsOf(…)` → `Answering.SlotsOf(…)`
  - `SpecOf(f)` → `f.AsSpec()`
  - `UseLine(…)` → `CustomField.UseLine(…)`
- No longer public, so a project cannot call them: `CheckedChange(…)`, `DayOf(…)`. They are the package's own now.
- Constants move: `DayShape` → `Answering.DayShape`, `KeyShape` → `Answering.KeyShape`, `MaxChips` → `Answering.MaxChips`, `NumberShape` → `Answering.NumberShape`.
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.CustomFields@2;`, then the calls above.
