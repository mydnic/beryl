<template>
    <UCard>
        <div class="flex gap-2 font-semibold px-2 mb-2 text-xs">
            <div class="w-6" />
            <div class="flex-1 min-w-0">
                Artist
            </div>
            <div class="flex-1 min-w-0">
                Title
            </div>
            <div class="flex-1 min-w-0">
                Album
            </div>
            <div class="min-w-20">
                Release
            </div>
            <div class="w-[170px]" />
        </div>
        <div class="flex gap-2 text-xs bg-slate-50 dark:bg-slate-800 px-2 mb-2 py-1 items-center">
            <div class="w-6">
                <UCheckbox
                    v-if="selectable"
                    :model-value="selected"
                    @update:model-value="(val) => $emit('toggle-select', music.id, val)"
                    aria-label="Select"
                />
            </div>
            <div class="flex-1 min-w-0">
                <UBadge
                    color="success"
                >
                    {{ music.artist }}
                </UBadge>
            </div>
            <div class="flex-1 min-w-0">
                <UBadge
                    color="success"
                >
                    {{ music.title }}
                </UBadge>
            </div>
            <div class="flex-1 min-w-0">
                <UBadge
                    color="success"
                >
                    {{ music.album }}
                </UBadge>
            </div>
            <div class="min-w-20">
                <UBadge
                    color="success"
                >
                    {{ music.release_year }}
                </UBadge>
            </div>
            <div class="w-[170px] flex justify-end">
                <UDropdownMenu
                    :items="[
                        [
                            {
                                label: 'Re Search Metadata',
                                icon: 'i-lucide-search',
                                onSelect: () => {
                                    $inertia.post(`/music/${music.id}/metadata`)
                                }
                            },
                            {
                                label: 'Doesn\'t need fixing',
                                icon: 'i-lucide-check-circle-2',
                                onSelect: markClean
                            },
                            {
                                label: 'Edit Manually',
                                icon: 'i-lucide-pencil',
                                onSelect: openEdit
                            },
                            {
                                label: 'Delete file (permanently)',
                                icon: 'i-lucide-trash',
                                color: 'error',
                                onSelect: openDeleteConfirm
                            }
                        ]
                    ]"
                >
                    <UButton
                        icon="i-lucide-ellipsis-vertical"
                        color="neutral"
                        variant="ghost"
                    />
                </UDropdownMenu>
            </div>
        </div>
        <div
            v-if="music.metadata_results?.length"
            class="mt-2"
        >
            <div class="px-2 mb-2">
                <UInput
                    v-model="resultsFilter"
                    icon="i-lucide-filter"
                    placeholder="Filter results by artist, title or album..."
                    size="xs"
                />
            </div>
            <div
                v-if="!filteredResults.length"
                class="px-2 pb-2 text-xs text-gray-500"
            >
                No results match "{{ resultsFilter }}".
            </div>
            <div
                v-else
                class="space-y-1 px-2 divide-slate-100 divide-y max-h-46 overflow-y-auto"
            >
                <div
                    v-for="result in filteredResults"
                    :key="result.id"
                    class="flex gap-2 font-semibold mb-2 pb-2 text-xs"
                >
                    <div class="flex-1 min-w-0">
                        <UBadge
                            v-if="result.artist"
                            :color="result.artist === music.artist ? 'success' : 'error'"
                            variant="subtle"
                        >
                            {{ result.artist }}
                        </UBadge>
                    </div>
                    <div class="flex-1 min-w-0">
                        <UBadge
                            :color="result.title === music.title ? 'success' : 'error'"
                            variant="subtle"
                        >
                            {{ result.title }}
                        </UBadge>
                    </div>
                    <div class="flex-1 min-w-0">
                        <UBadge
                            v-if="result.album"
                            variant="subtle"
                            :color="result.album === music.album ? 'success' : 'error'"
                        >
                            {{ result.album }}
                        </UBadge>
                    </div>
                    <div class="min-w-20">
                        <UBadge
                            v-if="result.release_year"
                            variant="subtle"
                            :color="result.release_year == music.release_year ? 'success' : 'error'"
                        >
                            {{ result.release_year }}
                        </UBadge>
                    </div>
                    <div class="w-[170px] items-center flex justify-end space-x-2">
                        <div>
                            <UBadge
                                variant="soft"
                                size="sm"
                                :color="{
                                    musicbrainz: 'warning',
                                    deezer: 'info',
                                    spotify: 'success',
                                    lastfm: 'error'
                                }[result.service]"
                            >
                                {{ result.service }} - {{ result.score }}%
                            </UBadge>
                        </div>

                        <UButton
                            icon="i-lucide-check-check"
                            color="neutral"
                            variant="ghost"
                            :loading="loading"
                            size="sm"
                            @click="applyMetadata(result)"
                        />
                    </div>
                </div>
            </div>
        </div>
        <div class="flex justify-between mt-2">
            <MusicPlayButton
                :music="music"
                size="sm"
            />
            <span class="text-xs text-gray-500">{{ music.filepath }}</span>
        </div>

        <!-- Edit Metadata Modal -->
        <UModal v-model:open="showEdit">
            <template #content>
                <div class="p-4 space-y-4">
                    <h3 class="text-base font-semibold">
                        Edit metadata
                    </h3>
                    <UForm
                        :state="editForm"
                        @submit.prevent="submitEdit"
                    >
                        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                            <UFormField label="Artist">
                                <UInput
                                    v-model="editForm.artist"
                                    placeholder="Artist"
                                />
                            </UFormField>
                            <UFormField label="Title">
                                <UInput
                                    v-model="editForm.title"
                                    placeholder="Title"
                                />
                            </UFormField>
                            <UFormField
                                label="Album"
                                class="sm:col-span-2"
                            >
                                <UInput
                                    v-model="editForm.album"
                                    placeholder="Album"
                                />
                            </UFormField>
                            <UFormField label="Release year">
                                <UInput
                                    v-model.number="editForm.year"
                                    type="number"
                                    placeholder="Year"
                                />
                            </UFormField>
                        </div>
                        <div class="mt-5 flex justify-end gap-2">
                            <UButton
                                variant="ghost"
                                color="neutral"
                                @click="showEdit = false"
                            >
                                Cancel
                            </UButton>
                            <UButton
                                type="submit"
                                icon="i-lucide-save"
                                :loading="loading"
                            >
                                Save
                            </UButton>
                        </div>
                    </UForm>
                </div>
            </template>
        </UModal>

        <!-- Delete Confirmation Modal -->
        <UModal v-model:open="showDeleteConfirm">
            <template #content>
                <div class="p-4 space-y-4">
                    <div class="flex items-start gap-3">
                        <UIcon
                            name="i-lucide-triangle-alert"
                            class="text-error mt-0.5 size-5 shrink-0"
                        />
                        <div>
                            <h3 class="text-base font-semibold">
                                Delete file permanently?
                            </h3>
                            <p class="text-sm text-gray-500 mt-1">
                                This will permanently delete the file from disk and remove it from your library. This action cannot be undone.
                            </p>
                        </div>
                    </div>
                    <div class="mt-3 flex justify-end gap-2">
                        <UButton
                            variant="ghost"
                            color="neutral"
                            @click="showDeleteConfirm = false"
                        >
                            Cancel
                        </UButton>
                        <UButton
                            color="error"
                            icon="i-lucide-trash"
                            :loading="loading"
                            @click="performDelete"
                        >
                            Delete
                        </UButton>
                    </div>
                </div>
            </template>
        </UModal>
    </UCard>
</template>

<script>
export default {
    name: 'MusicCard',

    props: {
        music: {
            type: Object,
            required: true
        },
        selectable: {
            type: Boolean,
            default: false
        },
        selected: {
            type: Boolean,
            default: false
        }
    },
    emits: ['toggle-select'],

    data () {
        return {
            loading: false,
            showEdit: false,
            showDeleteConfirm: false,
            resultsFilter: '',
            editForm: {
                artist: this.music.artist || '',
                title: this.music.title || '',
                album: this.music.album || '',
                year: this.music.release_year || ''
            }
        }
    },

    computed: {
        filteredResults () {
            const query = this.resultsFilter.trim().toLowerCase()

            if (!query) {
                return this.music.metadata_results
            }

            return this.music.metadata_results.filter(result => (
                [result.artist, result.title, result.album].some(
                    field => field?.toLowerCase().includes(query)
                )
            ))
        }
    },

    created () {
        // useEchoPublic(
        //     `music`,
        //     'MusicResultFetchedEvent',
        //     (e) => {
        //         if (e.music.id === this.music.id) {
        //             this.results = e.music.results
        //         }
        //     }
        // )
    },

    methods: {
        openEdit () {
            // Prefill each time in case music changed
            this.editForm = {
                artist: this.music.artist || '',
                title: this.music.title || '',
                album: this.music.album || '',
                year: this.music.release_year || ''
            }
            this.showEdit = true
        },

        submitEdit () {
            this.loading = true
            const metadata = { ...this.editForm }
            this.$inertia.post(`/music/${this.music.id}/apply-metadata`, { metadata }, {
                preserveScroll: true,
                onFinish: () => {
                    this.loading = false
                    this.showEdit = false
                    const toast = useToast()
                    toast.add({
                        title: 'Metadata updated',
                        description: 'Your changes have been applied.'
                    })
                }
            })
        },
        openDeleteConfirm () {
            this.showDeleteConfirm = true
        },

        performDelete () {
            this.loading = true
            this.$inertia.delete(`/music/${this.music.id}`, {
                onFinish: () => {
                    this.loading = false
                    this.showDeleteConfirm = false
                    const toast = useToast()
                    toast.add({
                        title: 'Music deleted successfully!',
                        description: 'The music file has been deleted.'
                    })
                }
            })
        },

        applyMetadata (result) {
            this.loading = true
            // Construire les métadonnées à partir du résultat sélectionné
            const metadata = {
                title: result.title,
                artist: result.artist,
                album: result.album,
                year: result.release_year || this.music.release_year
                // Ajouter d'autres métadonnées si nécessaire
            }

            // Envoyer les métadonnées au serveur pour mise à jour
            this.$inertia.post(`/music/${this.music.id}/apply-metadata`,
                { metadata, result },
                {
                    preserveScroll: true,
                    onFinish: () => {
                        this.loading = false
                    }
                }
            )

            // Fermer le tableau de comparaison
            this.selectedResult = null
        },

        markClean () {
            this.loading = true
            this.$inertia.post(`/music/${this.music.id}/mark-clean`, {}, {
                preserveScroll: true,
                onFinish: () => {
                    this.loading = false
                }
            })
        }
    }
}
</script>
