<script lang="ts">
  import Footer from './Footer.svelte';
  import FileToolbar from './FileToolbar.svelte';
  import DiffView from './DiffView.svelte';
  import { settings } from '$lib/stores/settings.svelte';

  interface Props {
    originalText?: string;
    modifiedText?: string;
    originalFilePath?: string;
    modifiedFilePath?: string;
    originalLanguage?: string;
    modifiedLanguage?: string;
    stats?: { additions: number; deletions: number; modified: number };
  }

  let {
    originalText = $bindable(''),
    modifiedText = $bindable(''),
    originalFilePath = $bindable(''),
    modifiedFilePath = $bindable(''),
    originalLanguage = $bindable('plaintext'),
    modifiedLanguage = $bindable('plaintext'),
    stats = $bindable({ additions: 0, deletions: 0, modified: 0 }),
  }: Props = $props();

  function handleStatsChange(newStats: { additions: number; deletions: number; modified: number }) {
    stats = newStats;
  }

  function handleOriginalLoad(content: string, path: string) {
    originalText = content;
    originalFilePath = path;
  }

  function handleModifiedLoad(content: string, path: string) {
    modifiedText = content;
    modifiedFilePath = path;
  }

  // Expose methods for parent component
  export function clear() {
    originalText = '';
    modifiedText = '';
    originalFilePath = '';
    modifiedFilePath = '';
    originalLanguage = 'plaintext';
    modifiedLanguage = 'plaintext';
  }

  export function swap() {
    const tempText = originalText;
    const tempPath = originalFilePath;
    const tempLang = originalLanguage;

    originalText = modifiedText;
    originalFilePath = modifiedFilePath;
    originalLanguage = modifiedLanguage;

    modifiedText = tempText;
    modifiedFilePath = tempPath;
    modifiedLanguage = tempLang;
  }
</script>

<div class="diff-viewer">
  <div class="editor-container">
    <div class="toolbars-row">
      <div class="toolbar-pane">
        <FileToolbar
          bind:filePath={originalFilePath}
          bind:language={originalLanguage}
          onLoad={handleOriginalLoad}
          side="original"
        />
      </div>
      <div class="toolbar-pane">
        <FileToolbar
          bind:filePath={modifiedFilePath}
          bind:language={modifiedLanguage}
          onLoad={handleModifiedLoad}
          side="modified"
        />
      </div>
    </div>
    <div class="editor-area">
      <DiffView
        {originalText}
        {modifiedText}
        {originalFilePath}
        {modifiedFilePath}
        {originalLanguage}
        {modifiedLanguage}
        fontSize={settings.fontSize}
        onStatsChange={handleStatsChange}
      />
    </div>
  </div>

  <Footer
    additions={stats.additions}
    deletions={stats.deletions}
    modified={stats.modified}
  />
</div>

<style>
  .diff-viewer {
    display: flex;
    flex-direction: column;
    height: 100%;
    background-color: var(--no-bg-primary);
  }

  .editor-container {
    flex: 1;
    min-height: 0;
    display: flex;
    flex-direction: column;
    border-radius: 4px;
    overflow: hidden;
    border: 1px solid var(--no-border);
    background-color: var(--no-bg-elevated);
  }

  .toolbars-row {
    display: flex;
    border-bottom: 1px solid var(--no-border);
  }

  .toolbar-pane {
    flex: 1;
    min-width: 0;
  }

  .toolbar-pane:first-child {
    border-right: 1px solid var(--no-border);
  }

  .editor-area {
    flex: 1;
    min-height: 0;
  }
</style>
