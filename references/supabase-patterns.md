# Supabase Testing Patterns

## Chained query mock (select + eq + order)

```ts
const mockFrom = vi.fn().mockReturnValue({
  select: vi.fn().mockReturnThis(),
  eq: vi.fn().mockReturnThis(),
  order: vi.fn().mockReturnThis(),
  limit: vi.fn().mockReturnThis(),
  data: [{ id: '1', title: 'Task' }],
  error: null,
});
vi.mocked(supabase.from).mockReturnValue(mockFrom() as any);
```

## Simulating RLS (Row Level Security) error

```ts
vi.mocked(supabase.from).mockReturnValue({
  select: vi.fn().mockReturnThis(),
  eq: vi.fn().mockResolvedValue({
    data: null,
    error: { code: '42501', message: 'permission denied' },
  }),
} as any);
```

## Storage upload mock

```ts
vi.mock('@/integrations/supabase/client', () => ({
  supabase: {
    storage: {
      from: vi.fn(() => ({
        upload: vi.fn().mockResolvedValue({ data: { path: 'avatars/user-1.jpg' }, error: null }),
        getPublicUrl: vi.fn(() => ({ data: { publicUrl: 'https://cdn.example.com/avatars/user-1.jpg' } })),
      })),
    },
  },
}));
```

## Edge Functions mock (via MSW)

```ts
import { http, HttpResponse } from 'msw';

http.post('*/functions/v1/send-email', async ({ request }) => {
  const body = await request.json();
  return HttpResponse.json({ success: true, id: 'email-123' });
}),
```

## Realtime subscriptions mock

```ts
const mockChannel = {
  on: vi.fn().mockReturnThis(),
  subscribe: vi.fn().mockReturnThis(),
  unsubscribe: vi.fn(),
};
vi.mocked(supabase.channel).mockReturnValue(mockChannel as any);

// Assert subscription was set up
expect(supabase.channel).toHaveBeenCalledWith('todos');
expect(mockChannel.on).toHaveBeenCalledWith('postgres_changes', expect.any(Object), expect.any(Function));
```

## Testing optimistic updates (React Query)

```ts
test('optimistically adds todo before server confirms', async () => {
  const user = userEvent.setup();
  server.use(
    http.post('*/rest/v1/todos', async () => {
      await delay(500); // Simulate slow server
      return HttpResponse.json({ id: '2', title: 'New task' });
    })
  );

  render(<TodoList />, { wrapper: createWrapper() });
  await user.type(screen.getByPlaceholderText(/add a task/i), 'New task');
  await user.keyboard('{Enter}');

  // Should appear immediately (optimistic)
  expect(screen.getByText('New task')).toBeInTheDocument();
});
```
