<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue';
import { useRoute, useRouter } from 'vue-router';
import client from '../api/client';
import { Editor, EditorContent } from '@tiptap/vue-3';
import StarterKit from '@tiptap/starter-kit';

const route = useRoute();
const router = useRouter();
const isEdit = route.params.id ? true : false;
const loading = ref(false);

const form = ref({
  title: '',
  content: '',
  mood: '',
});

const editor = ref(null);

const moods = ['Happy', 'Sad', 'Excited', 'Calm', 'Tired', 'Anxious'];

const fetchDiary = async () => {
  if (!isEdit) return;
  try {
    const response = await client.get(`/diaries/${route.params.id}`);
    const { title, content, mood } = response.data.data;
    form.value = { title, content, mood };
    if (editor.value) {
      editor.value.commands.setContent(content);
    }
  } catch (err) {
    console.error(err);
    router.push('/');
  }
};

const saveDiary = async () => {
  if (!editor.value) return;
  
  loading.value = true;
  form.value.content = editor.value.getHTML(); // Save HTML

  try {
    if (isEdit) {
      await client.put(`/diaries/${route.params.id}`, form.value);
    } else {
      await client.post('/diaries/', form.value);
    }
    router.push('/');
  } catch (err) {
    alert('Failed to save diary');
  } finally {
    loading.value = false;
  }
};

onMounted(() => {
  editor.value = new Editor({
    extensions: [
      StarterKit,
    ],
    content: '',
    onUpdate: () => {
      // form.value.content = editor.value.getHTML();
    },
    editorProps: {
        attributes: {
            class: 'prose prose-sm sm:prose lg:prose-lg xl:prose-2xl mx-auto focus:outline-none',
        },
    },
  });

  fetchDiary();
});

onBeforeUnmount(() => {
  editor.value.destroy();
});
</script>

<template>
  <div class="editor-container">
    <div class="glass-panel">
      <div class="editor-header">
        <input 
          v-model="form.title" 
          type="text" 
          placeholder="Title your day..." 
          class="title-input"
        />
        <div class="mood-selector">
          <select v-model="form.mood">
            <option value="" disabled>Select Mood</option>
            <option v-for="m in moods" :key="m" :value="m">{{ m }}</option>
          </select>
        </div>
      </div>
      
      <div v-if="editor" class="editor-toolbar">
        <button @click="editor.chain().focus().toggleBold().run()" :class="{ 'is-active': editor.isActive('bold') }">
            Bold
        </button>
        <button @click="editor.chain().focus().toggleItalic().run()" :class="{ 'is-active': editor.isActive('italic') }">
            Italic
        </button>
        <button @click="editor.chain().focus().toggleHeading({ level: 1 }).run()" :class="{ 'is-active': editor.isActive('heading', { level: 1 }) }">
            H1
        </button>
        <button @click="editor.chain().focus().toggleHeading({ level: 2 }).run()" :class="{ 'is-active': editor.isActive('heading', { level: 2 }) }">
            H2
        </button>
        <button @click="editor.chain().focus().toggleBulletList().run()" :class="{ 'is-active': editor.isActive('bulletList') }">
            List
        </button>
      </div>

      <div class="editor-content-wrapper">
        <editor-content :editor="editor" class="content-input" />
      </div>

      <div class="actions">
        <button @click="$router.push('/')" class="btn secondary">Cancel</button>
        <button @click="saveDiary" class="btn" :disabled="loading">
          {{ loading ? 'Saving...' : 'Save Entry' }}
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.editor-container {
  max-width: 900px;
  margin: 0 auto;
}

.title-input {
  font-size: 1.5rem;
  font-weight: bold;
  background: transparent;
  border: none;
  border-bottom: 2px solid var(--glass-border);
  border-radius: 0;
  padding: 0.5rem 0;
  margin-bottom: 1.5rem;
  width: 100%;
  color: white;
}

.title-input:focus {
  outline: none;
  border-bottom-color: var(--primary-color);
}

.mood-selector select {
  background: rgba(0, 0, 0, 0.2);
  color: white;
  padding: 0.5rem;
  border-radius: 0.5rem;
  border: 1px solid var(--glass-border);
  outline: none;
}

.editor-toolbar {
    display: flex;
    gap: 0.5rem;
    margin-bottom: 1rem;
    padding-bottom: 1rem;
    border-bottom: 1px solid var(--glass-border);
}

.editor-toolbar button {
    background: transparent;
    border: 1px solid var(--glass-border);
    color: #cbd5e1;
    padding: 0.3rem 0.6rem;
    border-radius: 0.3rem;
    cursor: pointer;
    font-size: 0.9rem;
}

.editor-toolbar button.is-active,
.editor-toolbar button:hover {
    background: var(--primary-color);
    color: white;
    border-color: var(--primary-color);
}

.editor-content-wrapper {
    min-height: 400px;
    background: rgba(0, 0, 0, 0.1);
    border-radius: 0.5rem;
    padding: 1rem;
}

.content-input {
    outline: none;
}

/* Tiptap Styles */
:deep(.ProseMirror) {
    outline: none;
    min-height: 380px;
    color: #e2e8f0;
    line-height: 1.6;
}
:deep(.ProseMirror ul) {
    list-style-type: disc;
    padding-left: 1.5rem;
}
:deep(.ProseMirror ol) {
    list-style-type: decimal;
    padding-left: 1.5rem;
}
:deep(.ProseMirror h1) {
    font-size: 1.8rem;
    font-weight: bold;
    margin-top: 1rem;
    margin-bottom: 0.5rem;
    color: white;
}
:deep(.ProseMirror h2) {
    font-size: 1.4rem;
    font-weight: bold;
    margin-top: 1rem;
    margin-bottom: 0.5rem;
    color: white;
}
:deep(.ProseMirror p) {
    margin-bottom: 1rem;
}

.actions {
  display: flex;
  justify-content: flex-end;
  gap: 1rem;
  margin-top: 1rem;
}

.secondary {
  background: transparent;
  border: 1px solid var(--glass-border);
}

.secondary:hover {
  background: rgba(255, 255, 255, 0.1);
}
</style>
