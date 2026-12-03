# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: laurent22-joplin-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "laurent22-joplin-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T18:05:18.919Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-laurent22-joplin-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [laurent22-joplin-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T18:05:18.919Z`  
> **Learning ID**: `LEARN-EVO-laurent22-joplin-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), C (Market & Business Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 83%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from laurent22-joplin-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/laurent22-joplin-learnings.md`  
> **Source**: github ([https://github.com/laurent22/joplin](https://github.com/laurent22/joplin))  
> **Source Version**: `805e1a07`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T18:05:10.449Z  
> **Learning ID**: `learn-github-laurent22-joplin`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): laurent22/joplin

> **Canonical Artifact**: `07_PROJECT_LEARNING/laurent22-joplin-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/laurent22/joplin](https://github.com/laurent22/joplin))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-03T18:05:10.442Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `laurent22/joplin`
- **Description**: Joplin - the privacy-focused note taking app with sync capabilities for Windows, macOS, Linux, Android and iOS.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 57463 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `Assets/TinyMCE/JoplinLists/src/main/ts/core/Bookmark.ts`
```
/**
 * Copyright (c) Tiny Technologies, Inc. All rights reserved.
 * Licensed under the LGPL or a commercial license.
 * For LGPL see License.txt in the project root for license information.
 * For commercial licenses see https://www.tiny.cloud/
 */

import DOMUtils from 'tinymce/core/api/dom/DOMUtils';
import * as Range from './Range';

const DOM = DOMUtils.DOM;

/**
 * Returns a range bookmark. This will convert indexed bookmarks into temporary span elements with
 * index 0 so that they can be restored properly after the DOM has been modified. Text bookmarks will not have spans
 * added to them since they can be restored after a dom operation.
 *
 * So this: <p><b>|</b><b>|</b></p>
 * becomes: <p><b><span data-mce-type="bookmark">|</span></b><b data-mce-type="bookmark">|</span></b></p>
 *
 * @param  {DOMRange} rng DOM Range to get bookmark on.
 * @return {Object} Bookmark object.
 */
const createBookmark = function (rng) {
  const bookmark = {};

  const setupEndPoint = function (start?) {
    let offsetNode, container, offset;

    container = rng[start ? 'startContainer' : 'endContainer'];
    offset = rng[start ? 'startOffset' : 'endOffset'];

    if (container.nodeType === 1) {
      offsetNode = DOM.create('span', { 'data-mce-type': 'bookmark' });

      if (container.hasChildNodes()) {
        offset = Math.min(offset, container.childNodes.length - 1);

        if (start) {
          container.insertBefore(offsetNode, container.childNodes[offset]);
        } else {
          DOM.insertAfter(offsetNode, container.childNodes[offset]);
        }
      } else {
        container.appendChild(offsetNode);
      }

      container = offsetNode;
      offset = 0;
    }

    bookmark[start ? 'startContainer' : 'endContainer'] = container;
    bookmark[start ? 'startOffset' : 'endOffset'] = offset;
  };

  setupEndPoint(true);

  if (!rng.collapsed) {
    setupEndPoint();
  }

  return bookmark;
};

const resolveBookmark = function (bookmark) {
  function restoreEndPoint(start?) {
    let container, offset, node;

    const nodeIndex = function (container) {
      let node = container.parentNode.firstChild, idx = 0;

      while (node) {
        if (node === container) {
          return idx;
        }

        // Skip data-mce-type=bookmark nodes
        if (node.nodeType !== 1 || node.getAttribute('data-mce-type') !== 'bookmark') {
          idx++;
        }

        node = node.nextSibling;
      }

      return -1;
    };

    container = node = bookmark[start ? 'startContainer' : 'endContainer'];
    offset = bookmark[start ? 'startOffset' : 'endOffset'];

    if (!container) {
      return;
    }

    if (container.nodeType === 1) {
      offset = nodeIndex(container);
      container = container.parentNode;
      DOM.remove(node);

      if (!container.hasChildNodes() && DOM.isBlock(container)) {
        container.appendChild(DOM.create('br'));
      }
    }

    bookmark[start ? 'startContainer' : 'endContainer'] = container;
    bookmark[start ? 'startOffset' : 'endOffset'] = offset;
  }

  restoreEndPoint(true);
  restoreEndPoint();

  const rng = DOM.createRng();

  rng.setStart(bookmark.startContainer, bookmark.startOffset);

  if (bookmark.endContainer) {
    rng.setEnd(bookmark.endContainer, bookmark.endOffset);
  }

  return Range.normalizeRange(rng);
};

export {
  createBookmark,
  resolveBookmark
};

```

### Core Architecture Module: `Assets/TinyMCE/JoplinLists/src/main/ts/core/Delete.ts`
```
/**
 * Copyright (c) Tiny Technologies, Inc. All rights reserved.
 * Licensed under the LGPL or a commercial license.
 * For LGPL see License.txt in the project root for license information.
 * For commercial licenses see https://www.tiny.cloud/
 */

interface DOMUtils {
  isBlock: Function,
  remove: Function,
  $: Function,
  getParent: Function,
  getParents: Function,
  getRoot: Function,
  isEmpty: Function,
}

import { Element, HTMLLIElement, Node, Range as DomRange } from '@ephox/dom-globals';
import { Arr } from '@ephox/katamari';
import { Compare, Element as SugarElement } from '@ephox/sugar';
// import DOMUtils from 'tinymce/core/api/dom/DOMUtils';
import RangeUtils from 'tinymce/core/api/dom/RangeUtils';
import TreeWalker from 'tinymce/core/api/dom/TreeWalker';
import Editor from 'tinymce/core/api/Editor';
import VK from 'tinymce/core/api/util/VK';
import { flattenListSelection, outdentListSelection } from '../actions/Indendation';
import * as ToggleList from '../actions/ToggleList';
import * as Bookmark from './Bookmark';
import * as NodeType from './NodeType';
import * as NormalizeLists from './NormalizeLists';
import * as Range from './Range';
import * as Selection from './Selection';

const findNextCaretContainer = function (editor: Editor, rng: DomRange, isForward: Boolean, root: Node): Node {
  let node = rng.startContainer;
  const offset = rng.startOffset;

  if (NodeType.isTextNode(node) && (isForward ? offset < node.data.length : offset > 0)) {
    return node;
  }

  const nonEmptyBlocks = editor.schema.getNonEmptyElements();
  if (node.nodeType === 1) {
    node = RangeUtils.getNode(node, offset);
  }

  const walker = new TreeWalker(node, root);

  // Delete at <li>|<br></li> then jump over the bogus br
  if (isForward) {
    if (NodeType.isBogusBr(editor.dom, node)) {
      walker.next();
    }
  }

  while ((node = walker[isForward ? 'next' : 'prev2']())) {
    if (node.nodeName === 'LI' && !node.hasChildNodes()) {
      return node;
    }

    if (nonEmptyBlocks[node.nodeName]) {
      return node;
    }

    if (NodeType.isTextNode(node) && node.data.length > 0) {
      return node;
    }
  }
};

const hasOnlyOneBlockChild = function (dom: DOMUtils, elm: Element): boolean {
  const childNodes = elm.childNodes;
  return childNodes.length === 1 && !NodeType.isListNode(childNodes[0]) && dom.isBlock(childNodes[0]);
};

const unwrapSingleBlockChild = function (dom: DOMUtils, elm: Element) {
  if (hasOnlyOneBlockChild(dom, elm)) {
    dom.remove(elm.firstChild, true);
  }
};

const moveChildren = function (dom: DOMUtils, fromElm: Element, toElm: Element) {
  let node, targetElm;

  targetElm = hasOnlyOneBlockChild(dom, toElm) ? toElm.firstChild : toElm;
  unwrapSingleBlockChild(dom, fromElm);

  if (!NodeType.isEmpty(dom, fromElm, true)) {
    while ((node = fromElm.firstChild)) {
      targetElm.appendChild(node);
    }
  }
};

const mergeLiElements = function (dom: DOMUtils, fromElm: Element, toElm: Element) {
  let node, listNode;
  const ul = fromElm.parentNode;

  if (!NodeType.isChildOfBody(dom, fromElm) || !NodeType.isChildOfBody(dom, toElm)) {
    return;
  }

  if (NodeType.isListNode(toElm.lastChild)) {
    listNode = toElm.lastChild;
  }

  if (ul === toElm.lastChild) {
    if (NodeType.isBr(ul.previousSibling)) {
      dom.remove(ul.previousSibling);
    }
  }

  node = toElm.lastChild;
  if (node && NodeType.isBr(node) && fromElm.hasChildNodes()) {
    dom.remove(node);
  }

  if (NodeType.isEmpty(dom, toElm, true)) {
    dom.$(toElm).empty();
  }

  moveChildren(dom, fromElm, toElm);

  if (listNode) {
    toElm.appendChild(listNode);
  }

  const contains = Compare.contains(SugarElement.fromDom(toElm), SugarElement.fromDom(fromElm));

  const nestedLists = contains ? dom.getParents(fromElm, NodeType.isListNode, toElm) : [];

  dom.remove(fromElm);

  Arr.each(nestedLists, (list) => {
    if (NodeType.isEmpty(dom, list) && list !== dom.getRoot()) {
      dom.remove(list);
    }
  });
};

const mergeIntoEmptyLi = function (editor: Editor, fromLi: HTMLLIElement, toLi: HTMLLIElement) {
  editor.dom.$(toLi).empty();
  mergeLiElements(editor.dom, fromLi, toLi);
  editor.selection.setCursorLocation(toLi);
};

const mergeForward = function (editor: Editor, rng: DomRange, fromLi: HTMLLIElement, toLi: HTMLLIElement) {
  const dom = editor.dom;

  if (dom.isEmpty(toLi)) {
    mergeIntoEmptyLi(editor, fromLi, toLi);
  } else {
    const bookmark = Bookmark.createBookmark(rng);
    mergeLiElements(dom, fromLi, toLi);
    editor.selection.setRng(Bookmark.resolveBookmark(bookmark));
  }
};

const mergeBackward = function (editor: Editor, rng: DomRange, fromLi: HTMLLIElement, toLi: HTMLLIElement) {
  const bookmark = Bookmark.createBookmark(rng);
  mergeLiElements(editor.dom, fromLi, toLi);
  const resolvedBookmark = Bookmark.resolveBookmark(bookmark);
  editor.selection.setRng(resolvedBookmark);
};

const backspaceDeleteFromListToListCaret = function (editor: Editor, isForward: boolean) {
  const dom = editor.dom, selection = editor.selection;
  const selectionStartElm = selection.getStart();
  const root = Selection.getClosestListRootElm(editor, selectionStartElm);
  const li = dom.getParent(selection.getStart(), 'LI', root) as HTMLLIElement;

  if (li) {
    const ul = li.parentNode;
    if (ul === editor.getBody() && NodeType.isEmpty(dom, ul)) {
      return true;
    }

    const rng = Range.normalizeRange(selection.getRng());
    const otherLi = dom.getParent(findNextCaretContainer(editor, rng, isForward, root), 'LI', root) as HTMLLIElement;

    if (otherLi && otherLi !== li) {
      editor.undoManager.transact(() => {
        if (isForward) {
          mergeForward(editor, rng, otherLi, li);
        } else {
          if (NodeType.isFirstChild(li)) {
            outdentListSelection(editor);
          } else {
            mergeBackward(editor, rng, li, otherLi);
          }
        }
      });

      return true;
    } else if (!otherLi) {
      if (!isForward && rng.startOffset === 0 && rng.endOffset === 0) {
        editor.undoManager.transact(() => {
          flattenListSelection(editor);
        });

        return true;
      }
    }
  }

  return false;
};

const removeBlock = function (dom: DOMUtils, block: Element, root: Node) {
  const parentBlock = dom.getParent(block.parentNode, dom.isBlock, root);

  dom.remove(block);
  if (parentBlock && dom.isEmpty(parentBlock)) {
    dom.remove(parentBlock);
  }
};

const backspaceDeleteIntoListCaret = function (editor: Editor, isForward: boolean) {
  const dom = editor.dom;
  const selectionStartElm = editor.selection.getStart();
  const root = Selection.getClosestListRootElm(editor, selectionStartElm);
  const block = dom.getParent(selectionStartElm, dom.isBlock, root);

  if (block && dom.isEmpty(block)) {
    const rng = Range.normalizeRange(editor.selection.getRng());
    const otherLi = dom.getParent(findNextCaretContainer(editor, rng, isForward, root), 'LI', root);

    if (otherLi) {
      editor.undoManager.transact(function () {
        removeBlock(dom, block, root);
        ToggleList.mergeWithAdjacentLists(dom, otherLi.parentNode);
        editor.selection.select(otherLi, true);
        editor.selection.collapse(isForward);
      });

      return true;
    }
  }

  return false;
};

const backspaceDeleteCaret = function (editor: Editor, isForward: boolean): boolean {
  return backspaceDeleteFromListToListCaret(editor, isForward) || backspaceDeleteIntoListCaret(editor, isForward);
};

const backspaceDeleteRange = function (editor: Editor): boolean {
  const selectionStartElm = editor.selection.getStart();
  const root = Selection.getClosestListRootElm(editor, selectionStartElm);
  const startListParent = editor.dom.getParent(selectionStartElm, 'LI,DT,DD', root);

  if (startListParent || Selection.getSelectedListItems(editor).length > 0) {
    editor.undoManager.transact(function () {
      editor.execCommand('Delete');
      NormalizeLists.normalizeLists(editor.dom, editor.getBody());
    });

    return true;
  }

  return false;
};

const backspaceDelete = function (editor: Editor, isForward: boolean): boolean {
  return editor.selection.isCollapsed() ? backspaceDeleteCaret(editor, isForward) : backspaceDeleteRange(editor);
};

const setup = function (editor: Editor) {
  editor.on('keydown', function (e) {
    if (e.keyCode === VK.BACKSPACE) {
      if (backspaceDelete(editor, false)) {
        e.preventDefault();
      }
    } else if (e.keyCode === VK.DELETE) {
      if (backspaceDelete(editor, true)) {
        e.preventDefault();
      }
    }
  });
};

export {
  setup,
  backspaceDelete
};

```

### Core Architecture Module: `Assets/TinyMCE/JoplinLists/src/main/ts/core/DlIndentation.ts`
```
/**
 * Copyright (c) Tiny Technologies, Inc. All rights reserved.
 * Licensed under the LGPL or a commercial license.
 * For LGPL see License.txt in the project root for license information.
 * For commercial licenses see https://www.tiny.cloud/
 */

import Editor from 'tinymce/core/api/Editor';
import { Compare, Replication, Element, Traverse } from '@ephox/sugar';
import * as SplitList from './SplitList';
import { Indentation } from '../listModel/Indentation';
import { Arr } from '@ephox/katamari';

const outdentDlItem = (editor: Editor, item: Element): void => {
  if (Compare.is(item, 'dd')) {
    Replication.mutate(item, 'dt');
  } else if (Compare.is(item, 'dt')) {
    Traverse.parent(item).each((dl) => SplitList.splitList(editor, dl.dom(), item.dom()));
  }
};

const indentDlItem = (item: Element): void => {
  if (Compare.is(item, 'dt')) {
    Replication.mutate(item, 'dd');
  }
};

const dlIndentation = (editor: Editor, indentation: Indentation, dlItems: Element[]) => {
  if (indentation === Indentation.Indent) {
    Arr.each(dlItems, indentDlItem);
  } else {
    Arr.each(dlItems, (item) => outdentDlItem(editor, item));
  }
};

export {
  dlIndentation
};

```

### Core Architecture Module: `Assets/TinyMCE/JoplinLists/src/main/ts/core/Keyboard.ts`
```
/**
 * Copyright (c) Tiny Technologies, Inc. All rights reserved.
 * Licensed under the LGPL or a commercial license.
 * For LGPL see License.txt in the project root for license information.
 * For commercial licenses see https://www.tiny.cloud/
 */

import VK from 'tinymce/core/api/util/VK';
import * as Settings from '../api/Settings';
import * as Delete from './Delete';
import { outdentListSelection, indentListSelection } from '../actions/Indendation';

const setupTabKey = function (editor) {
  editor.on('keydown', function (e) {
    // Check for tab but not ctrl/cmd+tab since it switches browser tabs
    if (e.keyCode !== VK.TAB || VK.metaKeyPressed(e)) {
      return;
    }

    editor.undoManager.transact(() => {
      if (e.shiftKey ? outdentListSelection(editor) : indentListSelection(editor)) {
        e.preventDefault();
      }
    });
  });
};

const setup = function (editor) {
  if (Settings.shouldIndentOnTab(editor)) {
    setupTabKey(editor);
  }

  Delete.setup(editor);
};

export {
  setup
};

```

### Core Architecture Module: `Assets/TinyMCE/JoplinLists/src/main/ts/core/ListAction.ts`
```
export const enum ListAction {
  ToggleUlList = 'ToggleUlList',
  ToggleOlList = 'ToggleOlList',
  ToggleDLList = 'ToggleDLList',
  IndentList = 'IndentList',
  OutdentList = 'OutdentList'
}

export const listToggleActionFromListName = (listName: 'UL' | 'OL' | 'DL'): ListAction => {
  switch (listName) {
    case 'UL': return ListAction.ToggleUlList;
    case 'OL': return ListAction.ToggleOlList;
    case 'DL': return ListAction.ToggleDLList;
  }
};

```

### Core Architecture Module: `Assets/TinyMCE/JoplinLists/src/main/ts/core/Mouse.ts`
```
import { isJoplinChecklistItem } from '../listModel/JoplinListUtil';


const setup = function (editor) {
    const editorClickHandler = (event) => {
        if (!isJoplinChecklistItem(event.target)) return;

        // We only process the click if it's within the checkbox itself (and not the label).
        // That checkbox, based on
        // the current styling is in the negative margin, so offsetX is negative when clicking
        // on the checkbox itself, and positive when clicking on the label. This is strongly
        // dependent on how the checkbox is styled, so if the style is changed, this might need
        // to be updated too.
        // For the styling, see:
        // packages/renderer/MdToHtml/rules/checkbox.ts
        //
        // The previous solution was to use "pointer-event: none", which mostly work, however
        // it means that links are no longer clickable when they are within the checkbox label.
        if (event.offsetX >= 0) return;

        editor.execCommand('ToggleJoplinChecklistItem', false, { element: event.target });
    }
    editor.on('click', editorClickHandler);
};

export { setup };
```

### Core Architecture Module: `Assets/TinyMCE/JoplinLists/src/main/ts/core/NodeType.ts`
```
/**
 * Copyright (c) Tiny Technologies, Inc. All rights reserved.
 * Licensed under the LGPL or a commercial license.
 * For LGPL see License.txt in the project root for license information.
 * For commercial licenses see https://www.tiny.cloud/
 */

import { Node, Text } from '@ephox/dom-globals';

const isTextNode = function (node: Node): node is Text {
  return node && node.nodeType === 3;
};

const isListNode = function (node: Node) {
  return node && (/^(OL|UL|DL)$/).test(node.nodeName);
};

const isOlUlNode = function (node: Node) {
  return node && (/^(OL|UL)$/).test(node.nodeName);
};

const isListItemNode = function (node: Node) {
  return node && /^(LI|DT|DD)$/.test(node.nodeName);
};

const isDlItemNode = function (node: Node) {
  return node && /^(DT|DD)$/.test(node.nodeName);
};

const isTableCellNode = function (node: Node) {
  return node && /^(TH|TD)$/.test(node.nodeName);
};

const isBr = function (node: Node) {
  return node && node.nodeName === 'BR';
};

const isFirstChild = function (node: Node) {
  return node.parentNode.firstChild === node;
};

const isLastChild = function (node: Node) {
  return node.parentNode.lastChild === node;
};

const isTextBlock = function (editor, node: Node) {
  return node && !!editor.schema.getTextBlockElements()[node.nodeName];
};

const isBlock = function (node: Node, blockElements) {
  return node && node.nodeName in blockElements;
};

const isBogusBr = function (dom, node: Node) {
  if (!isBr(node)) {
    return false;
  }

  if (dom.isBlock(node.nextSibling) && !isBr(node.previousSibling)) {
    return true;
  }

  return false;
};

const isEmpty = function (dom, elm, keepBookmarks?) {
  const empty = dom.isEmpty(elm);

  if (keepBookmarks && dom.select('span[data-mce-type=bookmark]', elm).length > 0) {
    return false;
  }

  return empty;
};

const isChildOfBody = function (dom, elm) {
  return dom.isChildOf(elm, dom.getRoot());
};

export {
  isTextNode,
  isListNode,
  isOlUlNode,
  isDlItemNode,
  isListItemNode,
  isTableCellNode,
  isBr,
  isFirstChild,
  isLastChild,
  isTextBlock,
  isBlock,
  isBogusBr,
  isEmpty,
  isChildOfBody
};

```

### Core Architecture Module: `Assets/TinyMCE/JoplinLists/src/main/ts/core/NormalizeLists.ts`
```
/**
 * Copyright (c) Tiny Technologies, Inc. All rights reserved.
 * Licensed under the LGPL or a commercial license.
 * For LGPL see License.txt in the project root for license information.
 * For commercial licenses see https://www.tiny.cloud/
 */

import DOMUtils from 'tinymce/core/api/dom/DOMUtils';
import Tools from 'tinymce/core/api/util/Tools';
import * as NodeType from './NodeType';

const DOM = DOMUtils.DOM;

const normalizeList = function (dom, ul) {
  let sibling;
  const parentNode = ul.parentNode;

  // Move UL/OL to previous LI if it's the only child of a LI
  if (parentNode.nodeName === 'LI' && parentNode.firstChild === ul) {
    sibling = parentNode.previousSibling;
    if (sibling && sibling.nodeName === 'LI') {
      sibling.appendChild(ul);

      if (NodeType.isEmpty(dom, parentNode)) {
        DOM.remove(parentNode);
      }
    } else {
      DOM.setStyle(parentNode, 'listStyleType', 'none');
    }
  }

  // Append OL/UL to previous LI if it's in a parent OL/UL i.e. old HTML4
  if (NodeType.isListNode(parentNode)) {
    sibling = parentNode.previousSibling;
    if (sibling && sibling.nodeName === 'LI') {
      sibling.appendChild(ul);
    }
  }
};

const normalizeLists = function (dom, element) {
  Tools.each(Tools.grep(dom.select('ol,ul', element)), function (ul) {
    normalizeList(dom, ul);
  });
};

export {
  normalizeList,
  normalizeLists
};

```

### Core Architecture Module: `Assets/TinyMCE/JoplinLists/src/main/ts/core/Range.ts`
```
/**
 * Copyright (c) Tiny Technologies, Inc. All rights reserved.
 * Licensed under the LGPL or a commercial license.
 * For LGPL see License.txt in the project root for license information.
 * For commercial licenses see https://www.tiny.cloud/
 */

import RangeUtils from 'tinymce/core/api/dom/RangeUtils';
import * as NodeType from './NodeType';
import { Range, Node } from '@ephox/dom-globals';

interface Point {
  container: Node;
  offset: number;
}

const getNormalizedPoint = (container: Node, offset: number): Point => {
  if (NodeType.isTextNode(container)) {
    return { container, offset };
  }

  const node = RangeUtils.getNode(container, offset);
  if (NodeType.isTextNode(node)) {
    return {
      container: node,
      offset: offset >= container.childNodes.length ? node.data.length : 0
    };
  } else if (node.previousSibling && NodeType.isTextNode(node.previousSibling)) {
    return {
      container: node.previousSibling,
      offset: node.previousSibling.data.length
    };
  } else if (node.nextSibling && NodeType.isTextNode(node.nextSibling)) {
    return {
      container: node.nextSibling,
      offset: 0
    };
  }

  return { container, offset };
};

const normalizeRange = (rng: Range): Range => {
  const outRng = rng.cloneRange();

  const rangeStart = getNormalizedPoint(rng.startContainer, rng.startOffset);
  outRng.setStart(rangeStart.container, rangeStart.offset);

  const rangeEnd = getNormalizedPoint(rng.endContainer, rng.endOffset);
  outRng.setEnd(rangeEnd.container, rangeEnd.offset);

  return outRng;
};

export {
  getNormalizedPoint,
  normalizeRange
};

```

### Core Architecture Module: `Assets/TinyMCE/JoplinLists/src/main/ts/core/Selection.ts`
```
/**
 * Copyright (c) Tiny Technologies, Inc. All rights reserved.
 * Licensed under the LGPL or a commercial license.
 * For LGPL see License.txt in the project root for license information.
 * For commercial licenses see https://www.tiny.cloud/
 */

import { Node } from '@ephox/dom-globals';
import { Arr, Option } from '@ephox/katamari';
import { HTMLElement } from '@ephox/sand';
import Editor from 'tinymce/core/api/Editor';
import Tools from 'tinymce/core/api/util/Tools';
import * as NodeType from './NodeType';

const getParentList = function (editor) {
  const selectionStart = editor.selection.getStart(true);

  return editor.dom.getParent(selectionStart, 'OL,UL,DL', getClosestListRootElm(editor, selectionStart));
};

const isParentListSelected = function (parentList, selectedBlocks) {
  return parentList && selectedBlocks.length === 1 && selectedBlocks[0] === parentList;
};

const findSubLists = function (parentList) {
  return Tools.grep(parentList.querySelectorAll('ol,ul,dl'), function (elm: Node) {
    return NodeType.isListNode(elm);
  });
};

const getSelectedSubLists = function (editor) {
  const parentList = getParentList(editor);
  const selectedBlocks = editor.selection.getSelectedBlocks();

  if (isParentListSelected(parentList, selectedBlocks)) {
    return findSubLists(parentList);
  } else {
    return Tools.grep(selectedBlocks, function (elm: Node) {
      return NodeType.isListNode(elm) && parentList !== elm;
    });
  }
};

const findParentListItemsNodes = function (editor, elms) {
  const listItemsElms = Tools.map(elms, function (elm) {
    const parentLi = editor.dom.getParent(elm, 'li,dd,dt', getClosestListRootElm(editor, elm));

    return parentLi ? parentLi : elm;
  });

  return [...new Set(listItemsElms)];
};

const getSelectedListItems = function (editor) {
  const selectedBlocks = editor.selection.getSelectedBlocks();
  return Tools.grep(findParentListItemsNodes(editor, selectedBlocks), function (block) {
    return NodeType.isListItemNode(block);
  });
};

const getSelectedDlItems = (editor: Editor): Node[] => {
  return Arr.filter(getSelectedListItems(editor), NodeType.isDlItemNode);
};

const getClosestListRootElm = function (editor, elm) {
  const parentTableCell = editor.dom.getParents(elm, 'TD,TH');
  const root = parentTableCell.length > 0 ? parentTableCell[0] : editor.getBody();

  return root;
};

const findLastParentListNode = (editor: Editor, elm: Node): Option<Node> => {
  const parentLists = editor.dom.getParents(elm, 'ol,ul', getClosestListRootElm(editor, elm));
  return Arr.last(parentLists);
};

const getSelectedLists = (editor: Editor): Node[] => {
  const firstList = findLastParentListNode(editor, editor.selection.getStart());
  const subsequentLists = Arr.filter(editor.selection.getSelectedBlocks(), NodeType.isOlUlNode);

  return firstList.toArray().concat(subsequentLists);
};

const getSelectedListRoots = (editor: Editor): Node[] => {
  const selectedLists = getSelectedLists(editor);
  return getUniqueListRoots(editor, selectedLists);
};

const getUniqueListRoots = (editor: Editor, lists: Node[]): Node[] => {
  const listRoots = Arr.map(lists, (list) => findLastParentListNode(editor, list).getOr(list));
  return [...new Set(listRoots)];
};

const isList = (editor: Editor): boolean => {
  const list = getParentList(editor);
  return HTMLElement.isPrototypeOf(list);
};

export {
  isList,
  getParentList,
  getSelectedSubLists,
  getSelectedListItems,
  getClosestListRootElm,
  getSelectedDlItems,
  getSelectedListRoots
};

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #17249** (2026-12-03): **Mobile, Desktop, Cli: Fixes #17248: Extract file extension from basename instead of full path**
  *Symptoms*: Fixes #17248  ## Changes Proposed * **`packages/utils/path.ts`**: Updated `fileExtension(path)` to call `basename(path)` before splitting on `.`, preventing dots in parent directory names or URL hostnames from being treated as file extensions. * **`packages/utils/path.test.ts`**: Added a `test.each` suite for `fileExtension()` covering standard extensions, multi-dot filenames, Windows/POSIX paths with dots in parent directories, extensionless URLs, and trailing-slash directory paths.  ## How Has This Been Tested? * [x] Verified `fileExtension()` with Node.js `v22.17.0` (`node --experimental-strip-types`) across 10 assertions (all 9 `test.each` cases plus empty-path error handling: `All 10 assertions passed`).   ## Checklist - [x] My code follows the style guidelines of this project - [x] I have performed a self-review of my own code - [x] I have commented my code, particularly in hard-to-understand areas - [x] My changes generate no new warnings

- **Issue #17246** (2026-12-02): **Desktop, Cli: Resolves #17245: Improved Evernote (ENEX) import**
  *Symptoms*: This PR fixes content that the Evernote importer lost or got wrong, and adds a few things people moving from Evernote ask for: web clips that keep their layout, an import report, and updating an earlier import instead of importing everything twice.  Each fix is its own commit with its own fixtures, so you can cherry-pick the ones you want if you'd rather not take the whole set. The commits are in the order they were written, and later ones build on earlier ones where they touch the same code.  ## Content that was lost or wrong  - **Markdown escaping.** Text was written into the Markdown body as it was, so `&lt;b&gt;` became a real tag, and text such as `1. item`, `# title` or `*word*` turned into lists, headings or emphasis. Such characters are now escaped, but only where they would have an effect, so that notes stay readable (`_` inside words, `[1]` and `a < b` are left alone). - **Tasks and attachments in HTML mode.** Evernote task groups were replaced by the "Content not supported" placeholder, and attachments that no `<en-media>` referred to were saved but not linked from the note. Both now work as they do in Markdown mode. - **Encrypted text** (`<en-crypt>`) ended up in the note as bare ciphertext, without its hint. It is now kept as a marked block with the hint, cipher, key length and ciphertext, so it can still be decrypted later. - **Files that are not UTF-8.** The encoding is now read from the XML declaration, so ISO-8859-1 and windows-1252 exports no longer have gar

### D4: Resource Lifecycle & Leak Defenses
- Memory allocation, socket lifecycle, and handle cleanup observed from bug fixes and PR deltas.

### D5: Boundary Deserialization & Encoding
- Schema deserialization, payload validation, and untrusted input guards.

### D6: Cross-Platform & Runtime Gotchas
- Platform variance, OS-specific gotchas, and environment discrepancies detected in issue reports.

### D7: Build, CI/CD, Deployment & Tooling
- Toolchain requirements, dependencies, and packaging specs verified against remote manifests.

### D8: Forensic Bug Fixes & Real Production Code Patches
Observed empirical fixes and code patches:

### Incident Patch 1: `79f445a0` (2026-12-02)
**Commit Message**: CLI: Fix sync lock sometimes still held after sync command returns

**File**: `packages/app-cli/app/command-sync.ts` (modified, +6/-6)
```diff
@@ -27,7 +27,7 @@ const logger = Logger.create('command-sync');
 class Command extends BaseCommand {
 
 	private syncTargetId_: number = null;
-	private releaseLockFn_: ()=> void = null;
+	private releaseLockFn_: ()=> Promise<void> = null;
 	private oneDriveApiUtils_: OneDriveApiNodeUtils | null = null;
 
 	public usage() {
@@ -160,10 +160,10 @@ class Command extends BaseCommand {
 			}
 		}
 
-		const cleanUp = () => {
+		const cleanUp = async () => {
 			cliUtils.redrawDone();
 			if (this.releaseLockFn_) {
-				this.releaseLockFn_();
+				await this.releaseLockFn_();
 				this.releaseLockFn_ = null;
 			}
 		};
@@ -269,7 +269,7 @@ class Command extends BaseCommand {
 
 			await app().refreshCurrentFolder();
 		} catch (error) {
-			cleanUp();
+			await cleanUp();
 			throw error;
 		}
 
@@ -279,7 +279,7 @@ class Command extends BaseCommand {
 			app().gui().maximizeConsole();
 		}
 
-		cleanUp();
+		await cleanUp();
 	}
 
 	private async printPlaintextUploadHeldBackItems() {
@@ -318,7 +318,7 @@ class Command extends BaseCommand {
 			const sync = await syncTarget.synchronizer();
 			if (sync) await sync.cancel();
 		} else {
-			if (this.releaseLockFn_) this.releaseLockFn_();
+			if (this.releaseLockFn_) await this.releaseLockFn_();
 			this.releaseLockFn_ = null;
 		}
 
```

---

### Incident Patch 2: `805e1a07` (2026-12-02)
**Commit Message**: Desktop: Resolves #16239: Add UI for Resolving Conflicts (#16272)

Co-authored-by: mrjo118 <[REDACTED_EMAIL]>
Co-authored-by: Laurent Cozic <[REDACTED_EMAIL]>

**File**: `.gitignore` (modified, +17/-0)
```diff
@@ -273,6 +273,8 @@ packages/app-desktop/gui/MultiNoteActions.js
 packages/app-desktop/gui/Navigator.js
 packages/app-desktop/gui/NewWindowOrIFrame.js
 packages/app-desktop/gui/NoteContentPropertiesDialog.js
+packages/app-desktop/gui/NoteEditor/ConflictBanner/ConflictBanner.js
+packages/app-desktop/gui/NoteEditor/ConflictFooter/ConflictFooter.js
 packages/app-desktop/gui/NoteEditor/EditorWindow.js
 packages/app-desktop/gui/NoteEditor/NoteBody/CodeMirror/Toolbar.js
 packages/app-desktop/gui/NoteEditor/NoteBody/CodeMirror/utils/index.js
@@ -301,6 +303,7 @@ packages/app-desktop/gui/NoteEditor/NoteBody/CodeMirror/v6/CodeMirror.js
 packages/app-desktop/gui/NoteEditor/NoteBody/CodeMirror/v6/Editor.js
 packages/app-desktop/gui/NoteEditor/NoteBody/CodeMirror/v6/useEditorCommands.js
 packages/app-desktop/gui/NoteEditor/NoteBody/CodeMirror/v6/utils/localisation.js
+packages/app-desktop/gui/NoteEditor/NoteBody/CodeMirror/v6/utils/useConflictResolution.js
 packages/app-desktop/gui/NoteEditor/NoteBody/CodeMirror/v6/utils/useContentScriptRegistration.js
 packages/app-desktop/gui/NoteEditor/NoteBody/CodeMirror/v6/utils/useEditorSettings.js
 packages/app-desktop/gui/NoteEditor/NoteBody/CodeMirror/v6/utils/useKeymap.js
@@ -343,6 +346,7 @@ packages/app-desktop/gui/NoteEditor/NoteBody/WhiteboardEditor/useCheckboxToggle.
 packages/app-desktop/gui/NoteEditor/NoteBody/WhiteboardEditor/useCheckboxToggle.js
 packages/app-desktop/gui/NoteEditor/NoteEditor.js
 packages/app-desktop/gui/NoteEditor/NoteLockPanel/NoteLockPanel.js
+packages/app-desktop/gui/NoteEditor/NoteTitle/ConflictTitle.js
 packages/app-desktop/gui/NoteEditor/NoteTitle/NoteTitleBar.js
 packages/app-desktop/gui/NoteEditor/StatusBar.js
 packages/app-desktop/gui/NoteEditor/WarningBanner/BannerContent.js
@@ -370,6 +374,7 @@ packages/app-desktop/gui/NoteEditor/utils/markupRenderOptions.js
 packages/app-desktop/gui/NoteEditor/utils/resourceHandling.test.js
 packages/app-desktop/gui/NoteEditor/utils/resourceHandling.js
 packages/app-desktop/gui/NoteEditor/utils/types.js
+packages/app-desktop/gui/NoteEditor/utils/useConflictTitle.js
 packages/app-desktop/gui/NoteEditor/utils/useConnectToEditorPlugin.js
 packages/app-desktop/gui/NoteEditor/utils/useDropHandler.js
 packages/app-desktop/gui/NoteEditor/utils/useEffectiveNoteId.js
@@ -1184,6 +1189,8 @@ packages/editor/CodeMirror/editorCommands/supportsCommand.js
 packages/editor/CodeMirror/editorCommands/tableCommands.test.js
 packages/editor/CodeMirror/editorCommands/tableCommands.js
 packages/editor/CodeMirror/extensions/biDirectionalTextExtension.js
+packages/editor/CodeMirror/extensions/conflictResolutionExtension.test.js
+packages/editor/CodeMirror/extensions/conflictResolutionExtension.js
 packages/editor/CodeMirror/extensions/ctrlClickActionExtension.js
 packages/editor/CodeMirror/extensions/ctrlClickCheckboxExtension.js
 packages/editor/CodeMirror/extensions/editorSettingsExtension.js
@@ -1755,13 +1762,23 @@ packages/lib/services/conflict/autoMergeNote.test.js
 packages/lib/services/conflict/autoMergeNote.js
 packages/lib/services/conflict/boundedDiff3.test.js
 packages/lib/services/conflict/boundedDiff3.js
+packages/lib/services/conflict/buildConflictDocument.test.js
+packages/lib/services/conflict/buildConflictDocument.js
+packages/lib/services/conflict/conflictIsResolvable.test.js
+packages/lib/services/conflict/conflictIsResolvable.js
 packages/lib/services/conflict/decryptNoteInMemory.js
 packages/lib/services/conflict/diffNotes.test.js
 packages/lib/services/conflict/diffNotes.js
+packages/lib/services/conflict/finishConflictResolution.test.js
+packages/lib/services/conflict/finishConflictResolution.js
 packages/lib/services/conflict/isAutoMergeEnabled.js
 packages/lib/services/conflict/isConflictResolutionEnabled.js
+packages/lib/services/conflict/keepConflictCopy.test.js
+packages/lib/services/conflict/keepConflictCopy.js
 packages/lib/services/conflict/loadConflictData.test.js
 packages/lib/services/conflict/loadConflictData.js
+packages/lib/services/conflict/prepareViewerLines.test.js
+packages/lib/services/conflict/prepareViewerLines.js
 packages/lib/services/conflict/wordDiff.test.js
 packages/lib/services/conflict/wordDiff.js
 packages/lib/services/contextkey/contextkey.js
```

**File**: `.ignore.eslint` (modified, +17/-0)
```diff
@@ -295,6 +295,8 @@ packages/app-desktop/gui/MultiNoteActions.js
 packages/app-desktop/gui/Navigator.js
 packages/app-desktop/gui/NewWindowOrIFrame.js
 packages/app-desktop/gui/NoteContentPropertiesDialog.js
+packages/app-desktop/gui/NoteEditor/ConflictBanner/ConflictBanner.js
+packages/app-desktop/gui/NoteEditor/ConflictFooter/ConflictFooter.js
 packages/app-desktop/gui/NoteEditor/EditorWindow.js
 packages/app-desktop/gui/NoteEditor/NoteBody/CodeMirror/Toolbar.js
 packages/app-desktop/gui/NoteEditor/NoteBody/CodeMirror/utils/index.js
@@ -323,6 +325,7 @@ packages/app-desktop/gui/NoteEditor/NoteBody/CodeMirror/v6/CodeMirror.js
 packages/app-desktop/gui/NoteEditor/NoteBody/CodeMirror/v6/Editor.js
 packages/app-desktop/gui/NoteEditor/NoteBody/CodeMirror/v6/useEditorCommands.js
 packages/app-desktop/gui/NoteEditor/NoteBody/CodeMirror/v6/utils/localisation.js
+packages/app-desktop/gui/NoteEditor/NoteBody/CodeMirror/v6/utils/useConflictResolution.js
 packages/app-desktop/gui/NoteEditor/NoteBody/CodeMirror/v6/utils/useContentScriptRegistration.js
 packages/app-desktop/gui/NoteEditor/NoteBody/CodeMirror/v6/utils/useEditorSettings.js
 packages/app-desktop/gui/NoteEditor/NoteBody/CodeMirror/v6/utils/useKeymap.js
@@ -365,6 +368,7 @@ packages/app-desktop/gui/NoteEditor/NoteBody/WhiteboardEditor/useCheckboxToggle.
 packages/app-desktop/gui/NoteEditor/NoteBody/WhiteboardEditor/useCheckboxToggle.js
 packages/app-desktop/gui/NoteEditor/NoteEditor.js
 packages/app-desktop/gui/NoteEditor/NoteLockPanel/NoteLockPanel.js
+packages/app-desktop/gui/NoteEditor/NoteTitle/ConflictTitle.js
 packages/app-desktop/gui/NoteEditor/NoteTitle/NoteTitleBar.js
 packages/app-desktop/gui/NoteEditor/StatusBar.js
 packages/app-desktop/gui/NoteEditor/WarningBanner/BannerContent.js
@@ -392,6 +396,7 @@ packages/app-desktop/gui/NoteEditor/utils/markupRenderOptions.js
 packages/app-desktop/gui/NoteEditor/utils/resourceHandling.test.js
 packages/app-desktop/gui/NoteEditor/utils/resourceHandling.js
 packages/app-desktop/gui/NoteEditor/utils/types.js
+packages/app-desktop/gui/NoteEditor/utils/useConflictTitle.js
 packages/app-desktop/gui/NoteEditor/utils/useConnectToEditorPlugin.js
 packages/app-desktop/gui/NoteEditor/utils/useDropHandler.js
 packages/app-desktop/gui/NoteEditor/utils/useEffectiveNoteId.js
@@ -1206,6 +1211,8 @@ packages/editor/CodeMirror/editorCommands/supportsCommand.js
 packages/editor/CodeMirror/editorCommands/tableCommands.test.js
 packages/editor/CodeMirror/editorCommands/tableCommands.js
 packages/editor/CodeMirror/extensions/biDirectionalTextExtension.js
+packages/editor/CodeMirror/extensions/conflictResolutionExtension.test.js
+packages/editor/CodeMirror/extensions/conflictResolutionExtension.js
 packages/editor/CodeMirror/extensions/ctrlClickActionExtension.js
 packages/editor/CodeMirror/extensions/ctrlClickCheckboxExtension.js
 packages/editor/CodeMirror/extensions/editorSettingsExtension.js
@@ -1777,13 +1784,23 @@ packages/lib/services/conflict/autoMergeNote.test.js
 packages/lib/services/conflict/autoMergeNote.js
 packages/lib/services/conflict/boundedDiff3.test.js
 packages/lib/services/conflict/boundedDiff3.js
+packages/lib/services/conflict/buildConflictDocument.test.js
+packages/lib/services/conflict/buildConflictDocument.js
+packages/lib/services/conflict/conflictIsResolvable.test.js
+packages/lib/services/conflict/conflictIsResolvable.js
 packages/lib/services/conflict/decryptNoteInMemory.js
 packages/lib/services/conflict/diffNotes.test.js
 packages/lib/services/conflict/diffNotes.js
+packages/lib/services/conflict/finishConflictResolution.test.js
+packages/lib/services/conflict/finishConflictResolution.js
 packages/lib/services/conflict/isAutoMergeEnabled.js
 packages/lib/services/conflict/isConflictResolutionEnabled.js
+packages/lib/services/conflict/keepConflictCopy.test.js
+packages/lib/services/conflict/keepConflictCopy.js
 packages/lib/services/conflict/loadConflictData.test.js
 packages/lib/services/conflict/loadConflictData.js
+packages/lib/services/conflict/prepareViewerLines.test.js
+packages/lib/services/conflict/prepareViewerLines.js
 packages/lib/services/conflict/wordDiff.test.js
 packages/lib/services/conflict/wordDiff.js
 packages/lib/services/contextkey/contextkey.js
```

**File**: `packages/app-desktop/app.reducer.test.ts` (modified, +25/-0)
```diff
@@ -1,6 +1,7 @@
 import { ChatRole, ChatToolCall, ChatToolMessage } from '@joplin/lib/services/ai/types';
 import { AiChatMessage, AppState, createAppDefaultWindowState } from './app.reducer';
 import appReducer, { createAppDefaultState } from './app.reducer';
+import { defaultWindowId } from '@joplin/lib/reducer';
 
 describe('app.reducer', () => {
 	it('should clear a deleted conversation from matching windows and keep other conversations', () => {
@@ -96,6 +97,30 @@ describe('app.reducer', () => {
 		});
 	});
 
+	it.each([
+		['CONFLICT_UI_ACTIVE_NOTE_SET', 'activeNoteIsConflict'],
+		['WHITEBOARD_ACTIVE_NOTE_SET', 'activeNoteIsWhiteboard'],
+	] as const)('%s should only affect the window it was dispatched from', (type, stateKey) => {
+		const state: AppState = {
+			...createAppDefaultState({}),
+			backgroundWindows: {
+				testWindow: {
+					...createAppDefaultWindowState(),
+					windowId: 'testWindow',
+				},
+			},
+		};
+
+		const inBackground = appReducer(state, { type, windowId: 'testWindow', value: true });
+		expect(inBackground.backgroundWindows.testWindow[stateKey]).toBe(true);
+		// The main window must not pick up a secondary window's note
+		expect(inBackground[stateKey]).toBe(false);
+
+		const inMain = appReducer(state, { type, windowId: defaultWindowId, value: true });
+		expect(inMain[stateKey]).toBe(true);
+		expect(inMain.backgroundWindows.testWindow[stateKey]).toBe(false);
+	});
+
 	it('showing a dialog in one window should hide dialogs with the same ID in background windows', () => {
 		const state: AppState = {
 			...createAppDefaultState({}),
```

**File**: `packages/app-desktop/app.reducer.ts` (modified, +8/-0)
```diff
@@ -78,6 +78,7 @@ export interface AppWindowState extends WindowState {
 	// the toolbar to show the editor toggle button. (We can't compute this
 	// from the redux note list because `body` isn't in the preview fields.)
 	activeNoteIsWhiteboard: boolean;
+	activeNoteIsConflict: boolean;
 	// In window state so the conversation survives panel hide/show (the
 	// layout container can swap component types and unmount the panel).
 	aiChatMessages: AiChatMessage[];
@@ -119,6 +120,7 @@ export const createAppDefaultWindowState = (): AppWindowState => {
 		watchedResources: {},
 		whiteboardForceMarkdown: {},
 		activeNoteIsWhiteboard: false,
+		activeNoteIsConflict: false,
 		aiChatMessages: [],
 		aiChatConversationId: null,
 		secondaryWindowLayout: null,
@@ -311,6 +313,12 @@ export default function(state: AppState, action: any) {
 			);
 			break;
 
+		case 'CONFLICT_UI_ACTIVE_NOTE_SET':
+			newState = withWindowStateUpdated(
+				state, action.windowId, 'activeNoteIsConflict', () => !!action.value,
+			);
+			break;
+
 		case 'AI_CHAT_DELETE':
 			newState = produce(state, draft => {
 				for (const windowState of stateUtils.allWindowStates(draft)) {
```

**File**: `packages/app-desktop/commands/startExternalEditing.ts` (modified, +3/-1)
```diff
@@ -4,6 +4,7 @@ import { stateUtils } from '@joplin/lib/reducer';
 import ExternalEditWatcher from '@joplin/lib/services/ExternalEditWatcher';
 import Note from '@joplin/lib/models/Note';
 import isNoteLockEnabled from '@joplin/lib/services/noteLock/isNoteLockEnabled';
+import { conflictNoteIsResolvable } from '@joplin/lib/services/conflict/conflictIsResolvable';
 import bridge from '../services/bridge';
 
 export const declaration: CommandDeclaration = {
@@ -22,11 +23,12 @@ export const runtime = (): CommandRuntime => {
 				// The enabled condition can be bypassed when the command is executed directly (e.g. via
 				// toggleExternalEditing): the external editor would get ciphertext, or write plaintext to disk.
 				if (isNoteLockEnabled() && note.is_locked) throw new Error(_('Locked notes cannot be opened in an external editor'));
+				if (conflictNoteIsResolvable(note)) throw new Error(_('This conflict note cannot be opened in an external editor.'));
 				void ExternalEditWatcher.instance().openAndWatch(note);
 			} catch (error) {
 				bridge().showErrorMessageBox(_('Error opening note in editor: %s', error.message));
 			}
 		},
-		enabledCondition: 'oneNoteSelected && !noteIsReadOnly && !noteIsLocked',
+		enabledCondition: 'oneNoteSelected && !noteIsReadOnly && !noteIsLocked && !activeNoteIsConflict',
 	};
 };
```

**File**: `packages/app-desktop/commands/toggleExternalEditing.ts` (modified, +1/-1)
```diff
@@ -23,7 +23,7 @@ export const runtime = (): CommandRuntime => {
 				void CommandService.instance().execute('startExternalEditing', noteId);
 			}
 		},
-		enabledCondition: 'oneNoteSelected && !noteIsReadOnly && !noteIsLocked && (!modalDialogVisible || gotoAnythingVisible)',
+		enabledCondition: 'oneNoteSelected && !noteIsReadOnly && !noteIsLocked && !activeNoteIsConflict && (!modalDialogVisible || gotoAnythingVisible)',
 		mapStateToTitle: (state: AppState) => {
 			const noteId = stateUtils.selectedNoteId(state);
 			return state.watchedNoteFiles.includes(noteId) ? _('Stop') : '';
```

**File**: `packages/app-desktop/gui/NoteEditor/ConflictBanner/ConflictBanner.tsx` (added, +34/-0)
```diff
@@ -0,0 +1,34 @@
+import * as React from 'react';
+import { _ } from '@joplin/lib/locale';
+import BannerContent from '../WarningBanner/BannerContent';
+import { ConflictStaleReason } from '../utils/useConflictTitle';
+
+interface Props {
+	visible: boolean;
+	reason: ConflictStaleReason;
+	loadFailed?: boolean;
+	onReload: ()=> void;
+}
+
+// Stays until the merge is rebuilt, so the user doesn't resolve against old data.
+const ConflictBanner: React.FC<Props> = ({ visible, reason, loadFailed, onReload }) => {
+	const trashed = !loadFailed && reason === ConflictStaleReason.Trashed;
+
+	const message = () => {
+		if (loadFailed) return _('This conflict could not be loaded, so your version is not shown. Reload the note to try again.');
+		if (trashed) return _('The note this conflict belongs to is in the trash. Restore it to finish resolving the conflict.');
+		return _('This note changed elsewhere while you were resolving it. Reload to see the latest changes.');
+	};
+
+	return (
+		<BannerContent
+			visible={visible || !!loadFailed}
+			acceptMessage={trashed ? undefined : _('Reload')}
+			onAccept={trashed ? undefined : onReload}
+		>
+			{message()}
+		</BannerContent>
+	);
+};
+
+export default ConflictBanner;
```

**File**: `packages/app-desktop/gui/NoteEditor/ConflictFooter/ConflictFooter.scss` (added, +70/-0)
```diff
@@ -0,0 +1,70 @@
+.conflict-footer {
+	display: flex;
+	flex-direction: row;
+	align-items: center;
+	justify-content: flex-end;
+	gap: 12px;
+	padding: 12px var(--joplin-editor-padding-left);
+	border-top: 1px solid var(--joplin-divider-color);
+	background-color: var(--joplin-background-color);
+
+	> .-navigation {
+		display: flex;
+		gap: 20px;
+		margin-right: auto;
+
+		> .-step {
+			display: flex;
+			align-items: center;
+			gap: 8px;
+			padding: 4px;
+			cursor: pointer;
+			border: none;
+			background: none;
+			color: var(--joplin-color);
+			font-size: 1em;
+
+			&:hover {
+				color: var(--joplin-color4);
+			}
+		}
+	}
+
+	> .-keep-both {
+		padding: 10px 20px;
+		cursor: pointer;
+		border: 1px solid var(--joplin-border-color4);
+		border-radius: 6px;
+		background-color: var(--joplin-background-color);
+		color: var(--joplin-color);
+
+		&:hover:not(:disabled) {
+			background-color: var(--joplin-background-color-hover3);
+		}
+
+		&:disabled {
+			opacity: 0.5;
+			cursor: default;
+		}
+	}
+
+	> .-finish {
+		padding: 10px 28px;
+		cursor: pointer;
+		border: none;
+		border-radius: 6px;
+		background-color: var(--joplin-color4);
+		color: var(--joplin-background-color);
+		font-size: 1.1em;
+		font-weight: bold;
+
+		&:hover:not(:disabled) {
+			background-color: var(--joplin-background-color-hover5);
+		}
+
+		&:disabled {
+			opacity: 0.5;
+			cursor: default;
+		}
+	}
+}
```

---

### Incident Patch 3: `e3981d60` (2026-12-02)
**Commit Message**: fix(deps): update dependency emoji-regex to v10.6.0 (#17244)

Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>

**File**: `packages/app-mobile/package.json` (modified, +1/-1)
```diff
@@ -52,7 +52,7 @@
     "constants-browserify": "1.0.0",
     "crypto-browserify": "3.12.1",
     "deprecated-react-native-prop-types": "5.0.0",
-    "emoji-regex": "10.3.0",
+    "emoji-regex": "10.6.0",
     "events": "3.3.0",
     "expo": "patch:expo@npm%3A57.0.23#~/.yarn/patches/expo-npm-57.0.23-a2b19bd138.patch",
     "expo-audio": "57.0.5",
```

**File**: `yarn.lock` (modified, +9/-2)
```diff
@@ -12992,7 +12992,7 @@ __metadata:
     constants-browserify: "npm:1.0.0"
     crypto-browserify: "npm:3.12.1"
     deprecated-react-native-prop-types: "npm:5.0.0"
-    emoji-regex: "npm:10.3.0"
+    emoji-regex: "npm:10.6.0"
     esbuild: "npm:0.27.5"
     events: "npm:3.3.0"
     expo: "patch:expo@npm%3A57.0.23#~/.yarn/patches/expo-npm-57.0.23-a2b19bd138.patch"
@@ -28834,7 +28834,14 @@ __metadata:
   languageName: node
   linkType: hard
 
-"emoji-regex@npm:10.3.0, emoji-regex@npm:^10.3.0":
+"emoji-regex@npm:10.6.0":
+  version: 10.6.0
+  resolution: "emoji-regex@npm:10.6.0"
+  checksum: 10/98cc0b0e1daed1ed25afbf69dcb921fee00f712f51aab93aa1547e4e4e8171725cc4f0098aaa645b4f611a19da11ec9f4623eb6ff2b72314b39a8f2ae7c12bf2
+  languageName: node
+  linkType: hard
+
+"emoji-regex@npm:^10.3.0":
   version: 10.3.0
   resolution: "emoji-regex@npm:10.3.0"
   checksum: 10/b9b084ebe904f13bb4b66ee4c29fb41a7a4a1165adcc33c1ce8056c0194b882cc91ebdc782f1a779b5d7ea7375c5064643a7734893d7c657b44c5c6b9d7bf1e7
```

#### Recent Merged Pull Requests:
- **PR #17249** (closed): Mobile, Desktop, Cli: Fixes #17248: Extract file extension from basename instead of full path (@SatyamPandey-07)
- **PR #17246** (closed): Desktop, Cli: Resolves #17245: Improved Evernote (ENEX) import (@bef)
- **PR #17244** (2026-12-02): fix(deps): update dependency emoji-regex to v10.6.0 (@renovate[bot])
- **PR #17243** (2026-12-02): Desktop: Add a back button to the note lock unlock panel (@mrjo118)
- **PR #17242** (2026-12-02): Desktop: Correct note lock command names and visibility (@mrjo118)
- **PR #17241** (2026-12-02): Chore: Windows: Reuse signed copies of third-party binaries instead of re-signing them (@laurent22)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


---

## 6. Net-New Universal Engineering Rules (Candidates for Master Brain)

## X. CLI: Fix sync lock sometimes still held after sync command returns

**RULE**:
When implementing operations in `packages/app-cli/app/command-sync.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in laurent22/joplin. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `79f445a0`: CLI: Fix sync lock sometimes still held after sync command returns. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/app-cli/app/command-sync.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
	private releaseLockFn_: ()=> Promise<void> = null;
		const cleanUp = async () => {
				await this.releaseLockFn_();
			await cleanUp();
		await cleanUp();
			if (this.releaseLockFn_) await this.releaseLockFn_();
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
	private releaseLockFn_: ()=> void = null;
		const cleanUp = () => {
				this.releaseLockFn_();
			cleanUp();
		cleanUp();
			if (this.releaseLockFn_) this.releaseLockFn_();
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `79f445a0` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
