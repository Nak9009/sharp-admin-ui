# Form Page Example (Create / Edit)

Derived from `resources/views/livewire/admin/users/create.blade.php`.

## Pattern Highlights
- 2:1 responsive split layout (`grid-cols-1 lg:grid-cols-3 gap-6 items-start`) with sticky right sidebar (`lg:sticky lg:top-6`).
- Breadcrumbs passed directly to `<x-header :breadcrumbs="...">` with a Back/Cancel action button.
- `.fmp-widget-card` sections for logical grouping, image preview box with `<x-file>`, and `spinner="save..."` on the submit button.
- Dual-layer permission enforcement (`mount()` + `saveUser()`), toast feedback with redirect.

## Complete Example

```blade
<?php

use App\Enums\UserStatus;
use App\Helpers\FileHelper;
use App\Models\User;
use App\Traits\HasPermissionCheck;
use Illuminate\Validation\Rule;
use Livewire\Attributes\Layout;
use Livewire\Component;
use Livewire\WithFileUploads;
use Mary\Traits\Toast;
use Spatie\Permission\Models\Role;

new #[Layout('layouts.admin.app')] class extends Component
{
    use HasPermissionCheck;
    use Toast;
    use WithFileUploads;

    public string $first_name = '';
    public string $last_name = '';
    public string $username = '';
    public string $email = '';
    public string $password = '';
    public string $description = '';
    public $avatar = null;
    public array $selectedRoles = ['member'];
    public array $availableRoles = [];

    public function mount(): void
    {
        $this->authorizePermission('create users');
        $this->availableRoles = Role::orderBy('name')->pluck('name')->all();
    }

    public function saveUser(): void
    {
        $this->authorizePermission('create users');

        $rules = [
            'first_name' => 'required|string|max:128',
            'last_name' => 'required|string|max:128',
            'username' => 'required|string|max:64|unique:users,username',
            'email' => 'required|email|max:255|unique:users,email',
            'password' => 'required|string|min:8|max:255',
            'description' => 'nullable|string',
            'avatar' => 'nullable|image|max:2048',
        ];

        if (auth()->user()?->can('assign user roles')) {
            $rules['selectedRoles'] = ['required', 'array', 'min:1'];
            $rules['selectedRoles.*'] = ['string', Rule::in($this->availableRoles)];
        }

        $this->validate($rules);

        try {
            $data = [
                'first_name' => $this->first_name,
                'last_name' => $this->last_name,
                'username' => $this->username,
                'email' => $this->email,
                'password' => bcrypt($this->password),
                'description' => $this->description,
                'image' => 'default.png',
                'avatar_disk' => 'public',
            ];

            if ($this->avatar) {
                $upload = FileHelper::uploadFile(
                    $this->avatar,
                    config('uploads.users.avatars'),
                    config('settings.as3') === '1',
                    config('settings.as3_custom_domain', ''),
                );
                $data['image'] = $upload['name'];
                $data['avatar_disk'] = $upload['disk'];
            }

            $user = new User($data);
            $user->status = UserStatus::Active;
            $user->save();
            $user->syncRoles(auth()->user()?->can('assign user roles') ? $this->selectedRoles : ['member']);

            $this->success(title: __('users.create_success'), redirectTo: route('admin.users.index'));
        } catch (\Throwable $e) {
            $this->error(
                title: 'Error',
                description: __('users.save_error', ['message' => $e->getMessage()]),
                position: 'toast-top toast-end',
                icon: 'o-x-circle',
                css: 'alert-error',
                timeout: 4000,
            );
        }
    }
}; ?>

<section class="w-full space-y-6">
    <x-header
        :title="__('users.add_user')"
        :subtitle="__('users.subheading')"
        :breadcrumbs="[
            ['label' => __('dashboard.dashboard_title'), 'link' => route('admin.dashboard')],
            ['label' => __('users.header'), 'link' => route('admin.users.index')],
            ['label' => __('users.add_user')],
        ]"
    >
        <x-slot:actions>
            <x-button icon="o-arrow-left" :label="__('users.cancel')" :link="route('admin.users.index')" class="btn-sm lg:btn-md" />
        </x-slot:actions>
    </x-header>

    <form wire:submit.prevent="saveUser" class="grid grid-cols-1 lg:grid-cols-3 gap-6 items-start">
        <div class="lg:col-span-2 space-y-6">
            <div class="fmp-widget-card">
                <div class="fmp-widget-card-header">
                    <h2 class="fmp-widget-card-heading">{{ __('users.details') }}</h2>
                </div>
                <div class="fmp-widget-card-body space-y-4">
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <x-input :label="__('users.first_name')" wire:model="first_name" required />
                        <x-input :label="__('users.last_name')" wire:model="last_name" required />
                    </div>
                    <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                        <x-input :label="__('users.username')" wire:model="username" required />
                        <x-input :label="__('users.email')" wire:model="email" type="email" required />
                    </div>
                    <x-input :label="__('users.password')" wire:model="password" type="password" required />
                    <x-textarea :label="__('users.bio')" wire:model="description" rows="3" />
                </div>
            </div>
        </div>

        <div class="lg:col-span-1 space-y-6 lg:sticky lg:top-6">
            <div class="fmp-widget-card">
                <div class="fmp-widget-card-header">
                    <h2 class="fmp-widget-card-heading">{{ __('users.avatar') }}</h2>
                </div>
                <div class="fmp-widget-card-body space-y-4">
                    <div class="h-40 border border-dashed border-base-content/20 flex items-center justify-center overflow-hidden bg-base-200">
                        <img src="{{ $avatar ? $avatar->temporaryUrl() : asset('uploads/avatars/default.png') }}" alt="" class="object-contain h-full w-full" />
                    </div>
                    <x-file wire:model="avatar" accept="image/*" hint="Max 2MB" />

                    <div class="pt-3 border-t border-base-content/10 flex flex-col gap-2">
                        <x-button type="submit" icon="o-check" :label="__('users.save')" class="btn-primary w-full" spinner="saveUser" />
                        <x-button type="button" :label="__('users.cancel')" :link="route('admin.users.index')" class="btn-ghost w-full" />
                    </div>
                </div>
            </div>
        </div>
    </form>
</section>
```
