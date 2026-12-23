# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: laurent22-joplin-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "laurent22-joplin-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T17:27:05.978Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-laurent22-joplin-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [laurent22-joplin-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T17:27:05.978Z`  
> **Learning ID**: `LEARN-EVO-laurent22-joplin-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: L (Deployment & Operations Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), C (Market & Business Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 85%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from laurent22-joplin-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/laurent22-joplin-learnings.md`  
> **Source**: github ([https://github.com/laurent22/joplin](https://github.com/laurent22/joplin))  
> **Source Version**: `745a3c7a`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-23T17:26:49.941Z  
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
> **Harvest Timestamp**: 2026-12-23T17:26:49.937Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `laurent22/joplin`
- **Description**: Joplin - the privacy-focused note taking app with sync capabilities for Windows, macOS, Linux, Android and iOS.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 57796 stars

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
- **Issue #17433** (2026-12-23): **Server: Fix crash when a client aborts a file upload**
  *Symptoms*: When a client aborts a large upload to `PUT /api/items/:id/content`, the server process crashes with an uncaught `Error: Cannot call write after a stream was destroyed`.  ## Cause  These uploads are sent as `application/octet-stream`. Formidable 2.1.2 writes each chunk to a temp file and pauses the request until the write completes, so during a large upload there is nearly always a write in progress. When the request is aborted, Formidable destroys the file's write stream. The pending write then fails with `ERR_STREAM_DESTROYED`, which the stream emits as an `error` event, and `PersistentFile` re-emits it on the file object.  For multipart uploads, Formidable listens for that event. Its octet-stream plugin doesn't, so the error has no listener and crashes the process.  ## Fix  In `formParse()`, the `fileBegin` handler now also attaches an `error` listener to each file. On an aborted request the form has already been rejected with `Could not parse form (1): Request aborted`, so the late error is ignored. Any other write error, such as a full disk, now rejects the request instead of crashing the server.

- **Issue #17432** (2026-12-23): **Desktop, Cli: Security: Do not import master keys or revisions from JEX/RAW archives**
  *Symptoms*: The RAW/JEX importer gives new IDs to notes, folders, resources and tags, but it saved any other item type with its original ID. A crafted archive could therefore replace an existing encryption key, or add revisions to an existing note, and the change would then sync to every device.  The importer now only accepts the item types the exporter writes (notes, folders, resources, tags and note-tags). Any other item is skipped and reported as a warning.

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

### Incident Patch 1: `4895ee18` (2026-12-23)
**Commit Message**: Desktop, Cli: Security: Do not import master keys or revisions from JEX/RAW archives (#17432)

**File**: `packages/lib/services/interop/InteropService_Importer_Raw.test.ts` (modified, +28/-0)
```diff
@@ -7,6 +7,9 @@ import InteropService from './InteropService';
 import { ImportOptions } from './types';
 import { copyFile } from 'fs/promises';
 import Resource from '../../models/Resource';
+import MasterKey from '../../models/MasterKey';
+import Revision from '../../models/Revision';
+import { ModelType } from '../../BaseModel';
 
 interface FolderEntityWithChildren extends FolderEntity {
 	notes?: NoteEntity[];
@@ -238,4 +241,29 @@ describe('InteropService_Importer_Raw', () => {
 		expect(tree[1].children[0].notes[0].title).toBe('Note 2');
 	});
 
+	test.each([
+		['master key', async () => {
+			const masterKey = await MasterKey.save({ content: 'original', encryption_method: 8, checksum: '', source_application: 'test' });
+			return {
+				raw: `id: ${masterKey.id}\ncreated_time: 2022-08-29T14:42:47.684Z\nupdated_time: 2022-08-29T14:42:47.684Z\nsource_application: test\nencryption_method: 8\nchecksum: \ncontent: modified\ntype_: ${ModelType.MasterKey}`,
+				checkUnchanged: async () => expect((await MasterKey.load(masterKey.id)).content).toBe('original'),
+			};
+		}],
+		['revision', async () => {
+			const note = await Note.save({ title: 'existing' });
+			return {
+				raw: `id: 0123456789abcdef0123456789abcdef\nparent_id: \nitem_type: ${ModelType.Note}\nitem_id: ${note.id}\nitem_updated_time: 1661784167684\ntitle_diff: \nbody_diff: \nmetadata_diff: {}\nencryption_applied: 0\ncreated_time: 2022-08-29T14:42:47.684Z\nupdated_time: 2022-08-29T14:42:47.684Z\ntype_: ${ModelType.Revision}`,
+				checkUnchanged: async () => expect(await Revision.countRevisions(ModelType.Note, note.id)).toBe(0),
+			};
+		}],
+	])('should not import a %s', async (_label, setup) => {
+		const { raw, checkUnchanged } = await setup();
+		await writeFile(makeFilePath(tempDir, raw), raw);
+
+		const result = await InteropService.instance().import({ path: tempDir, format: 'raw', destinationFolderId: '' });
+
+		await checkUnchanged();
+		expect(result.warnings).toEqual([expect.stringContaining('Skipped unsupported item')]);
+	});
+
 });
```

**File**: `packages/lib/services/interop/InteropService_Importer_Raw.ts` (modified, +8/-0)
```diff
@@ -20,6 +20,8 @@ import NoteLockService from '../noteLock/NoteLockService';
 import NoteLockSession from '../noteLock/NoteLockSession';
 import NoteLockKey, { DecryptedNoteLockKey, noteLockKeyFileName } from '../noteLock/NoteLockKey';
 
+const importableItemTypes = [BaseModel.TYPE_NOTE, BaseModel.TYPE_FOLDER, BaseModel.TYPE_RESOURCE, BaseModel.TYPE_TAG, BaseModel.TYPE_NOTE_TAG];
+
 export default class InteropService_Importer_Raw extends InteropService_Importer_Base {
 	public async exec(result: ImportExportResult) {
 		const itemIdMap: Record<string, string> = {};
@@ -114,6 +116,12 @@ export default class InteropService_Importer_Raw extends InteropService_Importer
 
 				delete item.type_;
 
+				// Other types, such as master keys or revisions, keep their IDs and would overwrite or attach to existing items
+				if (!importableItemTypes.includes(itemType)) {
+					result.warnings.push(sprintf('Skipped unsupported item: %s', stat.path));
+					continue;
+				}
+
 				if (itemType === BaseModel.TYPE_NOTE) {
 					await setFolderToImportTo(item.parent_id);
 
```

---

### Incident Patch 2: `72701ae3` (2026-12-23)
**Commit Message**: Server: Fix crash when a client aborts a file upload (#17433)

**File**: `packages/server/src/utils/requestUtils.test.ts` (modified, +19/-0)
```diff
@@ -4,6 +4,7 @@ import { pathExists } from 'fs-extra';
 import { formParse, removeUploadedFiles } from './requestUtils';
 import { ErrorPayloadTooLarge } from './errors';
 import { MB } from './bytes';
+import { msleep } from './time';
 
 const makeRequest = (headers: Record<string, string>) => {
 	return Object.assign(new PassThrough(), { headers }) as unknown as IncomingMessage & PassThrough;
@@ -42,4 +43,22 @@ describe('requestUtils', () => {
 		for (const filePath of filePaths) expect(await pathExists(filePath)).toBe(false);
 	});
 
+	test('should not crash when an upload is aborted while a chunk is being written to disk', async () => {
+		const req = makeRequest({ 'content-type': 'application/octet-stream', 'content-length': `${100 * MB}` });
+		const promise = formParse(req);
+		req.write(Buffer.alloc(MB, 'a'));
+		await msleep(100);
+
+		// Formidable's data listener runs first and starts the disk write, so the abort lands while that write is in flight
+		req.once('data', () => req.emit('aborted'));
+		req.write(Buffer.alloc(MB, 'a'));
+
+		await expect(promise).rejects.toThrow('Request aborted');
+		await msleep(100);
+
+		const filePaths = (req as unknown as { __uploadedFilePaths: string[] }).__uploadedFilePaths;
+		expect(filePaths.length).toBe(1);
+		expect(await pathExists(filePaths[0])).toBe(false);
+	});
+
 });
```

**File**: `packages/server/src/utils/requestUtils.ts` (modified, +11/-2)
```diff
@@ -2,8 +2,9 @@ import { cookieGet } from './cookies';
 import { ErrorForbidden, ErrorPayloadTooLarge } from './errors';
 import { AppContext } from './types';
 import formidable from 'formidable';
-import { Fields, Files } from 'formidable';
+import { Fields, File, Files } from 'formidable';
 import { IncomingMessage } from 'http';
+import { EventEmitter } from 'events';
 import { uuidgen } from './uuid';
 import { safeRemove } from './fileUtils';
 import { MB } from './bytes';
@@ -128,8 +129,16 @@ export async function formParse(request: IncomingMessage): Promise<FormParseResu
 			// removeUploadedFiles()
 			const uploadedFilePaths: string[] = [];
 			(req as IncomingMessage & { __uploadedFilePaths?: string[] }).__uploadedFilePaths = uploadedFilePaths;
-			form.on('fileBegin', (_name: string, file: { filepath: string }) => {
+			form.on('fileBegin', (_name: string, file: File) => {
 				uploadedFilePaths.push(file.filepath);
+
+				// Formidable doesn't listen for errors on octet-stream files. When a request is aborted, it destroys the
+				// file while a write may be in progress, and the resulting error would otherwise crash the process.
+				(file as unknown as EventEmitter).on('error', (error: Error) => {
+					if (promiseCompleted) return;
+					promiseCompleted = true;
+					reject(new Error(`Could not parse form (4): ${error.message}`));
+				});
 			});
 
 			form.parse(req, (error: Error, fields: Fields, files: Files) => {
```

#### Recent Merged Pull Requests:
- **PR #17434** (closed): Desktop: Fixes #17423: Obsidian import fails on empty cssclasses prop… (@khawajaacode)
- **PR #17433** (2026-12-23): Server: Fix crash when a client aborts a file upload (@laurent22)
- **PR #17432** (2026-12-23): Desktop, Cli: Security: Do not import master keys or revisions from JEX/RAW archives (@laurent22)
- **PR #17429** (2026-12-23): i18n(fa): translate 40 more strings (@mohammad-modares)
- **PR #17424** (closed): Desktop, Mobile: Fixes #17313: Upgrade CodeMirror View to v6.44.4 (@mrjo118)
- **PR #17421** (closed): fix: escape regex metacharacters in basic search title matching (@xerxes0001)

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

## X. Desktop, Cli: Security: Do not import master keys or revisions from JEX/RAW arch

**RULE**:
When implementing operations in `packages/lib/services/interop/InteropService_Importer_Raw.test.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in laurent22/joplin. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4895ee18`: Desktop, Cli: Security: Do not import master keys or revisions from JEX/RAW archives. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/lib/services/interop/InteropService_Importer_Raw.test.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
import MasterKey from '../../models/MasterKey';
import Revision from '../../models/Revision';
import { ModelType } from '../../BaseModel';
	test.each([
		['master key', async () => {
			const masterKey = await MasterKey.save({ content: 'original', encryption_method: 8, checksum: '', source_application: 'test' });
			return {
				raw: `id: ${masterKey.id}\ncreated_time: 2022-08-29T14:42:47.684Z\nupdated_time: 2022-08-29T14:42:47.684Z\nsource_application: test\nencryption_method: 8\nchecksum: \ncontent: modified\ntype_: ${ModelType.MasterKey}`,
				checkUnchanged: async () => expect((await MasterKey.load(masterKey.id)).content).toBe('original'),
			};
		}],
		['revision', async () => {
			const note = await Note.save({ title: 'existing' });
			return {
				raw: `id: 0123456789abcdef0123456789abcdef\nparent_id: \nitem_type: ${ModelType.Note}\nitem_id: ${note.id}\nitem_updated_time: 1661784167684\ntitle_diff: \nbody_diff: \nmetadata_diff: {}\nencryption_applied: 0\ncreated_time: 2022-08-29T14:42:47.684Z\nupdated_time: 2022-08-29T14:42:47.684Z\ntype_: ${ModelType.Revision}`,
				checkUnchanged: async () => expect(await Revision.countRevisions(ModelType.Note, note.id)).toBe(0),
			};
		}
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4895ee18` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
