<script setup>
import { ref, computed, onMounted, watch } from 'vue'
import { 
  PlusIcon, 
  TrashIcon, 
  PencilIcon, 
  EyeIcon,
  EyeSlashIcon,
  MagnifyingGlassIcon,
  DocumentTextIcon,
  CalendarIcon,
  TagIcon
} from '@heroicons/vue/24/outline'

// State management
const notes = ref([])
const currentNote = ref(null)
const searchQuery = ref('')
const showSidebar = ref(true)
const isEditing = ref(false)

// Load notes from localStorage on mount
onMounted(() => {
  const savedNotes = localStorage.getItem('notes')
  if (savedNotes) {
    notes.value = JSON.parse(savedNotes)
  }
  
  // Create a default note if no notes exist
  if (notes.value.length === 0) {
    createNewNote()
  } else {
    currentNote.value = notes.value[0]
  }
})

// Save notes to localStorage whenever notes change
watch(notes, (newNotes) => {
  localStorage.setItem('notes', JSON.stringify(newNotes))
}, { deep: true })

// Computed properties
const filteredNotes = computed(() => {
  if (!searchQuery.value) return notes.value
  return notes.value.filter(note => 
    note.title.toLowerCase().includes(searchQuery.value.toLowerCase()) ||
    note.content.toLowerCase().includes(searchQuery.value.toLowerCase())
  )
})

const currentNoteIndex = computed(() => {
  return notes.value.findIndex(note => note.id === currentNote.value?.id)
})

// Methods
function createNewNote() {
  const newNote = {
    id: Date.now(),
    title: 'Untitled Note',
    content: '',
    createdAt: new Date().toISOString(),
    updatedAt: new Date().toISOString(),
    tags: []
  }
  notes.value.unshift(newNote)
  currentNote.value = newNote
  isEditing.value = true
}

function deleteNote(noteId) {
  const index = notes.value.findIndex(note => note.id === noteId)
  if (index !== -1) {
    notes.value.splice(index, 1)
    if (currentNote.value?.id === noteId) {
      currentNote.value = notes.value.length > 0 ? notes.value[0] : null
    }
  }
}

function selectNote(note) {
  currentNote.value = note
  isEditing.value = false
}

function updateNote() {
  if (currentNote.value) {
    currentNote.value.updatedAt = new Date().toISOString()
  }
}

function formatDate(dateString) {
  return new Date(dateString).toLocaleDateString('en-US', {
    month: 'short',
    day: 'numeric',
    year: 'numeric'
  })
}

function toggleSidebar() {
  showSidebar.value = !showSidebar.value
}
</script>

<template>
  <div class="h-screen bg-gray-50 flex">
    <!-- Sidebar -->
    <div v-if="showSidebar" class="w-80 bg-white border-r border-gray-200 flex flex-col">
      <!-- Header -->
      <div class="p-4 border-b border-gray-200">
        <div class="flex items-center justify-between mb-4">
          <h1 class="text-xl font-bold text-gray-900">Notebook</h1>
          <button 
            @click="createNewNote"
            class="btn btn-primary flex items-center gap-2"
          >
            <PlusIcon class="w-4 h-4" />
            New Note
          </button>
        </div>
        
        <!-- Search -->
        <div class="relative">
          <MagnifyingGlassIcon class="absolute left-3 top-1/2 transform -translate-y-1/2 w-4 h-4 text-gray-400" />
          <input
            v-model="searchQuery"
            type="text"
            placeholder="Search notes..."
            class="input pl-10"
          />
        </div>
      </div>

      <!-- Notes List -->
      <div class="flex-1 overflow-y-auto">
        <div v-if="filteredNotes.length === 0" class="p-4 text-center text-gray-500">
          No notes found
        </div>
        <div v-else class="p-2">
          <div
            v-for="note in filteredNotes"
            :key="note.id"
            @click="selectNote(note)"
            :class="[
              'p-3 rounded-lg cursor-pointer transition-all duration-200 mb-2',
              currentNote?.id === note.id 
                ? 'bg-primary-50 border border-primary-200' 
                : 'hover:bg-gray-50'
            ]"
          >
            <div class="flex items-start justify-between">
              <div class="flex-1 min-w-0">
                <h3 class="font-medium text-gray-900 truncate">{{ note.title }}</h3>
                <p class="text-sm text-gray-500 mt-1 line-clamp-2">{{ note.content }}</p>
                <div class="flex items-center gap-2 mt-2 text-xs text-gray-400">
                  <CalendarIcon class="w-3 h-3" />
                  {{ formatDate(note.updatedAt) }}
                </div>
              </div>
              <button
                @click.stop="deleteNote(note.id)"
                class="opacity-0 group-hover:opacity-100 p-1 text-gray-400 hover:text-red-500 transition-opacity"
              >
                <TrashIcon class="w-4 h-4" />
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Main Content -->
    <div class="flex-1 flex flex-col">
      <!-- Toolbar -->
      <div class="bg-white border-b border-gray-200 p-4">
        <div class="flex items-center justify-between">
          <div class="flex items-center gap-4">
            <button
              @click="toggleSidebar"
              class="p-2 text-gray-500 hover:text-gray-700 hover:bg-gray-100 rounded-lg"
            >
              <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
              </svg>
            </button>
            <div v-if="currentNote" class="flex items-center gap-2">
              <DocumentTextIcon class="w-5 h-5 text-gray-400" />
              <span class="text-sm text-gray-500">{{ formatDate(currentNote.updatedAt) }}</span>
            </div>
          </div>
          
          <div class="flex items-center gap-2">
            <button
              v-if="currentNote"
              @click="isEditing = !isEditing"
              :class="[
                'btn',
                isEditing ? 'btn-secondary' : 'btn-primary'
              ]"
            >
              <PencilIcon v-if="!isEditing" class="w-4 h-4" />
              <EyeIcon v-else class="w-4 h-4" />
              {{ isEditing ? 'View' : 'Edit' }}
            </button>
          </div>
        </div>
      </div>

      <!-- Editor/Viewer -->
      <div class="flex-1 p-6">
        <div v-if="!currentNote" class="flex items-center justify-center h-full">
          <div class="text-center">
            <DocumentTextIcon class="w-16 h-16 text-gray-300 mx-auto mb-4" />
            <h2 class="text-xl font-medium text-gray-500 mb-2">No note selected</h2>
            <p class="text-gray-400">Select a note from the sidebar or create a new one</p>
          </div>
        </div>

        <div v-else class="h-full">
          <!-- Title -->
          <div class="mb-6">
            <input
              v-if="isEditing"
              v-model="currentNote.title"
              @input="updateNote"
              type="text"
              placeholder="Note title..."
              class="text-2xl font-bold bg-transparent border-none outline-none w-full"
            />
            <h1 v-else class="text-2xl font-bold text-gray-900">{{ currentNote.title }}</h1>
          </div>

          <!-- Content -->
          <div class="h-full">
            <textarea
              v-if="isEditing"
              v-model="currentNote.content"
              @input="updateNote"
              placeholder="Start writing your note..."
              class="w-full h-full textarea text-gray-900 leading-relaxed"
              style="min-height: 400px;"
            ></textarea>
            
            <div v-else class="prose prose-gray max-w-none h-full overflow-y-auto">
              <div class="whitespace-pre-wrap text-gray-900 leading-relaxed">
                {{ currentNote.content || 'No content yet...' }}
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.line-clamp-2 {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.prose {
  @apply text-gray-900;
}

.prose p {
  @apply mb-4;
}

.prose h1, .prose h2, .prose h3, .prose h4, .prose h5, .prose h6 {
  @apply font-bold text-gray-900 mb-4;
}

.prose h1 { @apply text-2xl; }
.prose h2 { @apply text-xl; }
.prose h3 { @apply text-lg; }
</style>
