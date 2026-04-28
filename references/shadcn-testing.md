# Shadcn/ui Component Testing Patterns

> All Shadcn components render via Radix UI primitives. They're accessible by default,
> so prefer `getByRole` and `getByLabelText` over `getByTestId`.

## Dialog / AlertDialog

```tsx
test('opens and closes dialog', async () => {
  const user = userEvent.setup();
  render(<DeleteConfirmDialog />);

  await user.click(screen.getByRole('button', { name: /delete/i }));
  expect(screen.getByRole('dialog')).toBeInTheDocument();

  await user.click(screen.getByRole('button', { name: /cancel/i }));
  expect(screen.queryByRole('dialog')).not.toBeInTheDocument();
});
```

## Select (Radix)

```tsx
test('selects an option', async () => {
  const user = userEvent.setup();
  const onChange = vi.fn();

  render(<CategorySelect onValueChange={onChange} />);

  await user.click(screen.getByRole('combobox'));
  await user.click(screen.getByRole('option', { name: /work/i }));

  expect(onChange).toHaveBeenCalledWith('work');
});
```

## Combobox / Command

```tsx
test('filters and selects an item', async () => {
  const user = userEvent.setup();
  render(<ProjectCombobox />);

  await user.click(screen.getByRole('combobox'));
  await user.type(screen.getByPlaceholderText(/search/i), 'design');

  const option = await screen.findByRole('option', { name: /design system/i });
  await user.click(option);

  expect(screen.getByText(/design system/i)).toBeInTheDocument();
});
```

## Toast (Sonner — used by Lovable)

```tsx
import { Toaster } from 'sonner';

test('shows success toast after save', async () => {
  const user = userEvent.setup();
  render(
    <>
      <Toaster />
      <SaveButton />
    </>
  );

  await user.click(screen.getByRole('button', { name: /save/i }));
  expect(await screen.findByText(/saved successfully/i)).toBeInTheDocument();
});
```

## Sheet (Drawer)

```tsx
test('opens sheet on click', async () => {
  const user = userEvent.setup();
  render(<SettingsSheet />);

  await user.click(screen.getByRole('button', { name: /settings/i }));
  expect(await screen.findByRole('dialog')).toBeInTheDocument();
  expect(screen.getByText(/appearance/i)).toBeInTheDocument();
});
```

## DatePicker

```tsx
test('selects a date', async () => {
  const user = userEvent.setup();
  const onSelect = vi.fn();
  render(<DatePicker onSelect={onSelect} />);

  await user.click(screen.getByRole('button', { name: /pick a date/i }));
  // Calendar opens — click a day
  await user.click(screen.getByRole('gridcell', { name: '15' }));

  expect(onSelect).toHaveBeenCalled();
});
```

## Tabs

```tsx
test('switches tab content', async () => {
  const user = userEvent.setup();
  render(<SettingsTabs />);

  expect(screen.getByText(/general settings/i)).toBeVisible();

  await user.click(screen.getByRole('tab', { name: /notifications/i }));
  expect(screen.getByText(/email notifications/i)).toBeVisible();
});
```

## DataTable (TanStack Table)

```tsx
test('sorts by column on header click', async () => {
  const user = userEvent.setup();
  render(<TodoTable data={mockTodos} />);

  const rows = screen.getAllByRole('row');
  const firstRow = rows[1].textContent;

  await user.click(screen.getByRole('columnheader', { name: /title/i }));

  const sortedRows = screen.getAllByRole('row');
  expect(sortedRows[1].textContent).not.toBe(firstRow);
});
```
