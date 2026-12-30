# Form & Validation Guidelines

Source of truth:
- `resources/views/livewire/admin/users/create.blade.php`
- `resources/views/livewire/admin/artists/index.blade.php` (modal CRUD form)
- `resources/views/livewire/admin/settings/general.blade.php` (settings form)

## 1. Form Layouts

Choose the layout based on form complexity:
1. **Dedicated Create/Edit Page (`lg:grid-cols-3`)**:
   - Left (`lg:col-span-2 space-y-6`): Stacked `.fmp-widget-card` sections for primary fields (e.g., Details, Profile Info). Pair related short inputs in `grid grid-cols-1 sm:grid-cols-2 gap-4`.
   - Right (`lg:col-span-1 space-y-6 lg:sticky lg:top-6`): Metadata cards (roles, status toggles, avatar/media upload) + sticky Submit/Cancel buttons at the bottom of the primary sidebar card (`pt-3 border-t border-base-content/10 flex flex-col gap-2`).
2. **Inline CRUD Modal (`<x-modal>`)**:
   - For lightweight entities (Artists, Genres, Coupons, Languages): wrap fields inside `<x-form wire:submit.prevent="save...">` with `flex justify-end space-x-2` Cancel/Save actions at the bottom.
3. **Settings Form (`<x-settings.layout>`)**:
   - Single `<form wire:submit.prevent="save..." class="space-y-6">` using `grid grid-cols-1 md:grid-cols-2 gap-4` rows and a right-aligned submit footer (`flex justify-end pt-2 border-t border-base-content/10`).

## 2. Standard Form Controls

Always use MaryUI form components so labels, error messages, hints, and both Default/Sharp focus styles stay consistent:
- Text / Email / URL / Password / Date: `<x-input label="..." wire:model="..." type="..." placeholder="..." required />`
- Multi-line text: `<x-textarea label="..." wire:model="..." rows="3" />`
- Native select: `<x-select label="..." wire:model="..." :options="$options" option-label="label" option-value="value" placeholder="..." />`
- Searchable select (static list): `<x-choices-offline label="..." wire:model.defer="..." :options="$options" option-label="label" option-value="value" single clearable searchable />`
- Searchable select (async/relation): `<x-choices label="..." wire:model="..." :options="$searchable" search-function="searchItems" single searchable />`
- Boolean switch: `<x-toggle label="..." wire:model="is_public" />`
- Checkbox group: DaisyUI `<input type="checkbox" class="checkbox checkbox-sm" value="..." wire:model="selectedRoles" />` inside `<label class="flex items-center gap-2.5 text-sm cursor-pointer">`
- Rich text: MaryUI `<x-editor>` (TinyMCE 7 is loaded globally in `partials/head.blade.php`; image uploads post to the admin-authenticated `/mary/upload` route).
- File / Image upload: `<x-file wire:model="avatar" accept="image/*" hint="Max 2MB" />` paired with a preview box:
  ```blade
  <div class="h-40 border border-dashed border-base-content/20 flex items-center justify-center overflow-hidden bg-base-200">
      @if ($avatar)
          <img src="{{ $avatar->temporaryUrl() }}" alt="" class="object-contain h-full w-full" />
      @else
          <img src="{{ $existing_image ?? asset('uploads/avatars/default.png') }}" alt="" class="object-contain h-full w-full" />
      @endif
  </div>
  ```

## 3. Validation & Error Handling

- Declare rules either via Livewire `#[Rule('...')]` attributes on public properties or dynamically via `$this->validate($rules)` / `protected function rules(): array`.
- Always re-throw `ValidationException` when wrapping saves in `try / catch (\Throwable $e)` so inline field errors render cleanly:
  ```php
  try {
      $this->validate();
      $this->authorizePermission('create items');
      // ... persist
      $this->success(title: __('items.create_success'), redirectTo: route('admin.items.index'));
  } catch (\Illuminate\Validation\ValidationException $e) {
      throw $e;
  } catch (\Throwable $e) {
      $this->error(
          title: 'Error',
          description: $e->getMessage(),
          position: 'toast-top toast-end',
          icon: 'o-x-circle',
          css: 'alert-error',
          timeout: 4000,
      );
  }
  ```
- For custom inputs (e.g., checkbox arrays), render inline validation errors explicitly:
  ```blade
  @error('selectedRoles')
      <p class="text-xs text-error">{{ $message }}</p>
  @enderror
  ```

## 4. File Uploads

- Include `use WithFileUploads;` in the Livewire SFC.
- Route uploads through `App\Helpers\FileHelper::uploadFile($file, $folder, $useS3, $customDomain)` and delete replaced files via `FileHelper::deleteFile(...)` so local and S3/R2 storage configurations work seamlessly.
- Never allow arbitrary extensions; always validate `image` / `mimes:` and `max:` size limits.

## 5. Submit & Loading States

- Always attach `spinner="saveMethodName"` to primary submit buttons:
  ```blade
  <x-button type="submit" icon="o-check" label="{{ __('users.save') }}" class="btn-primary" spinner="saveUser" />
  ```
- `MaryButton` automatically sets `wire:target` and `wire:loading.attr="disabled"` when `spinner` is provided, preventing double submissions.
