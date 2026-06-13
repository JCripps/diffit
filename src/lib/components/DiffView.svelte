<script lang="ts">
  import { onDestroy } from 'svelte';
  import { FileDiff } from '@pierre/diffs';
  import { diffLines } from 'diff';

  interface Props {
    originalText: string;
    modifiedText: string;
    originalFilePath?: string;
    modifiedFilePath?: string;
    originalLanguage?: string;
    modifiedLanguage?: string;
    fontSize?: number;
    diffStyle?: 'split' | 'unified';
    onStatsChange?: (stats: { additions: number; deletions: number; modified: number }) => void;
  }

  let {
    originalText = '',
    modifiedText = '',
    originalFilePath = '',
    modifiedFilePath = '',
    originalLanguage = 'plaintext',
    modifiedLanguage = 'plaintext',
    fontSize = 14,
    diffStyle = 'split',
    onStatsChange,
  }: Props = $props();

  let wrapperEl: HTMLDivElement;
  let fileDiff: FileDiff | null = null;

  // The file toolbar uses Monaco-style language ids; map the few that differ
  // from Shiki's identifiers. Anything not listed is passed through as-is.
  const LANGUAGE_MAP: Record<string, string> = {
    plaintext: 'text',
    shell: 'bash',
  };

  function toShikiLang(lang: string): string {
    return LANGUAGE_MAP[lang] ?? lang;
  }

  function fileName(path: string, fallback: string): string {
    const name = path.split(/[\\/]/).pop();
    return name && name.length > 0 ? name : fallback;
  }

  // Mirror Monaco's stats semantics: a deletion block immediately followed by
  // an addition block counts as a modification (overlap), with any excess lines
  // attributed to additions/deletions.
  function computeStats(oldText: string, newText: string): { additions: number; deletions: number; modified: number } {
    const parts = diffLines(oldText, newText);
    let additions = 0;
    let deletions = 0;
    let modified = 0;

    for (let i = 0; i < parts.length; i++) {
      const part = parts[i];
      const count = part.count ?? 0;

      if (part.removed && parts[i + 1]?.added) {
        const addedCount = parts[i + 1].count ?? 0;
        modified += Math.min(count, addedCount);
        if (count > addedCount) {
          deletions += count - addedCount;
        } else if (addedCount > count) {
          additions += addedCount - count;
        }
        i++; // consume the paired addition block
      } else if (part.added) {
        additions += count;
      } else if (part.removed) {
        deletions += count;
      }
    }

    return { additions, deletions, modified };
  }

  // Single reactive effect: lazily create the FileDiff instance, keep its
  // options in sync, re-render whenever the inputs change, and report stats.
  $effect(() => {
    const oldText = originalText;
    const newText = modifiedText;
    const oldLang = originalLanguage;
    const newLang = modifiedLanguage;
    const oldPath = originalFilePath;
    const newPath = modifiedFilePath;
    const style = diffStyle;

    if (!wrapperEl) return;

    const options = { diffStyle: style, themeType: 'system' as const, overflow: 'scroll' as const };
    if (!fileDiff) {
      fileDiff = new FileDiff(options);
    } else {
      fileDiff.setOptions(options);
    }

    fileDiff.render({
      oldFile: { name: fileName(oldPath, 'original'), contents: oldText, lang: toShikiLang(oldLang) },
      newFile: { name: fileName(newPath, 'modified'), contents: newText, lang: toShikiLang(newLang) },
      containerWrapper: wrapperEl,
    });

    onStatsChange?.(computeStats(oldText, newText));
  });

  onDestroy(() => {
    fileDiff?.cleanUp();
    fileDiff = null;
  });
</script>

<div bind:this={wrapperEl} class="diff-view" style="--diffs-font-size: {fontSize}px"></div>

<style>
  .diff-view {
    width: 100%;
    height: 100%;
    overflow: auto;
  }
</style>
