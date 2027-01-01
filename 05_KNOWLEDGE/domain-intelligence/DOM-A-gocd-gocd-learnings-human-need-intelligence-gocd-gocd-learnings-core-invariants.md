# Domain A — Human & Need Intelligence: Human & Need Intelligence: gocd-gocd-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "gocd-gocd-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T20:52:24.333Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-gocd-gocd-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [gocd-gocd-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T20:52:24.333Z`  
> **Learning ID**: `LEARN-EVO-gocd-gocd-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain A (Human & Need Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), G (Architecture Intelligence), L (Deployment & Operations Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 70%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from gocd-gocd-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/gocd-gocd-learnings.md`  
> **Source**: github ([https://github.com/gocd/gocd](https://github.com/gocd/gocd))  
> **Source Version**: `eb19b3cc`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2027-01-01T20:51:34.173Z  
> **Learning ID**: `learn-github-gocd-gocd`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): gocd/gocd

> **Canonical Artifact**: `07_PROJECT_LEARNING/gocd-gocd-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/gocd/gocd](https://github.com/gocd/gocd))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2027-01-01T20:51:34.168Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `gocd/gocd`
- **Description**: GoCD - Continuous Delivery server main repository
- **Primary Language / Ecosystem**: Java
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 7449 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `server/src/main/webapp/WEB-INF/rails/app/assets/javascripts/field_state_replicator.js`
```
/*
 * Copyright Thoughtworks, Inc.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
FieldStateReplicator = function() {

  function update_state(self, id, originator) {
    const peers = self.id_fields_map[id];
    update_peers_state(self, id, originator, peers);
  }

  function update_peers_state(self, id, originator, peers) {
    const check_type = (originator.type === 'checkbox' || originator.type === 'radiobutton');
    const checked = check_type && originator.checked;
    const value = check_type || originator.value;
    peers.forEach(function (field) {
      if (check_type) {
        field.checked = checked;
      } else {
        field.value = value;
      }
    });
  }

  function init() {
    this.id_fields_map = {};
  }

  //js is single threaded :-)
  init.prototype.register = function(field, id) {
    const self = this;
    $(field).on('change', function () {
      update_state(self, id, field);
    });

    $(field).on('keyup', function () {
      update_state(self, id, field);
    });
    const peers = this.id_fields_map[id];
    if (peers) {
      peers.push(field);
      update_peers_state(this, id, peers[0], peers);
      return;
    }
    this.id_fields_map[id] = [field];
  };

  init.prototype.unregister = function(field, id) {
    const peers = this.id_fields_map[id];
    if (peers) {
      this.id_fields_map[id] = _.reject(peers, function(peer) {
        if (peer === field) {
          $(field).off('change');
          $(field).off('keyup');
          return true;
        } else {
          return false;
        }
      });
    }
  };

  return init;
}();

```

### Core Architecture Module: `server/src/main/webapp/WEB-INF/rails/app/assets/javascripts/util.js`
```
/*
 * Copyright Thoughtworks, Inc.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
Util = function() {
  // noinspection JSUnusedGlobalSymbols used directly from some ruby/rails code
  return {
    idToSelector(theId) {
      return `#${theId.replace(/([:.])/g,'\\$1')}`;
    },

    spinny(elementId) {
      if (_.isEmpty(elementId)) {return;}

      const element = $(Util.idToSelector(elementId));
      element.html('&nbsp;');
      element.addClass('spinny');
    },

    unspinny(elementId) {
      if (_.isEmpty(elementId)) {return;}

      const element = $(Util.idToSelector(elementId));
      element.removeClass('spinny');
    },

    ajaxUpdate(url, idForSpinner) {
      $("#message_pane").html('');
      AjaxRefreshers.disableAjax();
      Util.spinny(idForSpinner);
      $.ajax({
        url,
        type: 'post',
        dataType: 'json',
        headers: {
          'X-GoCD-Confirm': true,
          'Accept': 'application/vnd.go.cd+json'
        },
        complete() {
          Util.unspinny(idForSpinner);
          AjaxRefreshers.enableAjax();
        },
        error(xhr) {
          if (xhr.status === 401) {
            window.location = `${window.location.protocol}//${window.location.host}/go/auth/login`;
          }
          $("#message_pane").html(`<p class="error">${xhr.responseText}</p>`);
        }
      });
    }
  };
}();

```

### Core Architecture Module: `server/src/main/webapp/WEB-INF/rails/app/assets/javascripts/vsm_renderer.js`
```
/*
 * Copyright Thoughtworks, Inc.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
Graph_Renderer = function (container) {
  'use strict';
  var jContainer = $(container);
  var width = 200; // Default width of a node
  var height = 110; // Default height of a node
  var current, current_material;
  var isCurrent;
  var levels;
  var pipeline_gui;
  var nodeClassName = '';
  var maxWidth = 100; //width of svg container
  var maxHeight = 100; //height of svg container
  var svg;
  var noInstanceMessage = "No instance of this pipeline has run for any of the direct upstream dependency revision.";
  var analyticsModeEnabled = false;
  var selectPipelineCallback;
  var selectMaterialCallback;

  Graph_Renderer.prototype.invoke = function (vsm) {
    current = vsm.current_pipeline;
    current_material = vsm.current_material;
    levels = vsm.levels;

    if (current != null && current != undefined) {
      jContainer.append('<div class="highlight"></div>');
    }

    renderEntities(levels);
    materialBoxCreation();
    resetContainerPosition();
    if (d3) {
      renderConnections(levels);
    }

    initMiniMap();
    addBehaviors();
  };

  var highlightCurrentNode = function highlightCurrentNode() {
    $(".current").addClass("vsm-current-node");
  };

  var removeNodeSelection = function removeNodeSelection() {
    $(".current").removeClass("vsm-current-node");
    $(".other-node").removeClass("vsm-other-node");
  };

  var hoverOnMaterial = function () {
    var isSelected = $(this).hasClass("vsm-other-node") || $(this).hasClass("vsm-current-node");
    !isSelected && $(this).find('.onhover-material-overlay').removeClass("hidden");
  };

  var hoverOutMaterial = function () {
    $(this).find('.onhover-material-overlay').addClass("hidden");
  };

  var hoverOnPipeline = function () {
    var isSelected = $(this).hasClass("vsm-other-node");
    !isSelected && $(this).find('.onhover-pipeline-overlay').removeClass("hidden");
  };

  var hoverOutPipeline = function () {
    $(this).find('.onhover-pipeline-overlay').addClass("hidden");
  };

  var addPipelineOnHoverSelectStyles = function () {
    $("<div class=\"onhover-pipeline-overlay hidden\">" +
      "   <div class=\"plus-symbol\">+</div><div class=\"click-text\">select pipeline</div>" +
      "</div>").appendTo('.vsm-entity.pipeline');

    $(".vsm-entity.pipeline.other-node").on('mouseover', hoverOnPipeline).on('mouseout', hoverOutPipeline);
  };

  var addMaterialOnHoverSelectStyles = function () {
    $("<div class=\"onhover-material-overlay hidden\">" +
      "    <div class=\"plus-symbol\">+</div><div class=\"click-text\">select material</div>" +
      "</div>").appendTo('.vsm-entity.material');

    $(".vsm-entity.material.other-node").on('mouseover', hoverOnMaterial).on('mouseout', hoverOutMaterial);
  };

  var removePipelineOnHoverStyles = function () {
    $(".onhover-pipeline-overlay").remove();
    $(".vsm-entity.pipeline.other-node").off('mouseover', hoverOnPipeline).off('mouseout', hoverOutPipeline);
  };

  var removeMaterialOnHoverStyles = function () {
    $(".onhover-material-overlay").remove();
    $(".vsm-entity.material.other-node").off('mouseover', hoverOnMaterial).off('mouseout', hoverOutMaterial);
  };

  function hideMultiplePipelineInstances() {
    $('.vsm-entity.pipeline .show-more').addClass("hidden");

    $('.vsm-entity.pipeline .instances').get().forEach(function (instances) {
      const jInstances = $(instances);
      if (jInstances.children().length > 1) {
        jInstances.children().get().forEach(function (instance, index) {
          if (index !== 0) {
            $(instance).addClass("hidden");
          }
        });
      }
    });
  }

  Graph_Renderer.prototype.enableAnalyticsMode = function () {
    if (analyticsModeEnabled) {
      return;
    }
    analyticsModeEnabled = true;
    const container = $('#vsm-container');
    container.height(container.height() - 92);

    const pipelines = $('.vsm-entity.pipeline');
    $('.vsm-entity.pipeline a').css({"pointer-events": "none"});
    $('.vsm-entity.material').on("click", selectMaterial);
    pipelines.on("click", selectPipeline);
    pipelines.addClass("vsm-pipeline-node");
    pipelines.removeClass("expanded");
    $('.vsm-entity.pipeline h3 a').addClass("vsm-pipeline-unclickable-name");
    $('.vsm-entity.pipeline .pipeline_actions').addClass("hidden");
    $('.vsm-entity.pipeline .instances .instance .vsm_link_wrapper').addClass("hidden");
    $('.vsm-entity.pipeline .instances .instance .duration').addClass("hidden");
    hideMultiplePipelineInstances();

    addPipelineOnHoverSelectStyles();
    addMaterialOnHoverSelectStyles();

    highlightCurrentNode();
  };

  Graph_Renderer.prototype.disableAnalyticsMode = function () {
    analyticsModeEnabled = false;
    $('.vsm-entity a').css({"pointer-events": "auto"});
    const container = $('#vsm-container');
    container.height(container.height() + 92);

    const materials = $('.vsm-entity.material');
    const pipelines = $('.vsm-entity.pipeline');
    materials.css({"pointer-events": "auto"});
    materials.off('click', selectMaterial);
    pipelines.off('click', selectPipeline);
    pipelines.removeClass("vsm-pipeline-node");

    $('div.show-more:contains("less...")').parent().addClass('expanded');
    $('.vsm-entity.pipeline h3 a').removeClass("vsm-pipeline-unclickable-name");
    $('.vsm-entity.pipeline .pipeline_actions').removeClass("hidden");
    $('.vsm-entity.pipeline .instances .instance .vsm_link_wrapper').removeClass("hidden");
    $('.vsm-entity.pipeline .instances .instance .duration').removeClass("hidden");
    $('.vsm-entity.pipeline .instances .instance').removeClass("hidden");
    $('.vsm-entity.pipeline .show-more').removeClass("hidden");

    removePipelineOnHoverStyles();
    removeMaterialOnHoverStyles();

    removeNodeSelection();
  };

  Graph_Renderer.prototype.resetAnalyticsMode = function () {
    $(".other-node").removeClass("vsm-other-node");
  };

  Graph_Renderer.prototype.registerSelectPipelineCallback = function (callback) {
    selectPipelineCallback = callback;
  };

  Graph_Renderer.prototype.registerSelectMaterialCallback = function (callback) {
    selectMaterialCallback = callback;
  };

  var clearCurrentSelection = function clearCurrentSelection() {
    $(".other-node").removeClass("vsm-other-node");
  };

  var selectMaterial = function selectMaterial(e) {
    e.stopPropagation();
    clearCurrentSelection();

    var vsmEntity = $(this).closest('.vsm-entity');
    $(vsmEntity).addClass("vsm-other-node");
    $(vsmEntity).find('.onhover-material-overlay').addClass("hidden");
    selectMaterialCallback(vsmEntity.data("material-name"), vsmEntity.data("fingerprint"), vsmEntity.data("level"));
  };

  var selectPipeline = function selectPipeline() {
    clearCurrentSelection();

    var vsmEntity = $(this).closest('.vsm-entity');
    if ($(vsmEntity).hasClass('vsm-current-node')) {
      return;
    }

    $(vsmEntity).addClass("vsm-other-node");
    $(vsmEntity).find('.onhover-pipeline-overlay').addClass("hidden");
    selectPipelineCallback(vsmEntity.data("pipeline-name"), vsmEntity.data("level"));
  };

  function resetContainerPosition() {
    jContainer.scrollTop(0);
    jContainer.scrollLeft(0);
  }

  // Needs to match logic within stage_overview_shim_for_vsm.tsx which makes placement decisions based on nodes
  function sanitizeVsmNodeId(id) {
    // Pipeline names can have periods in them; for unknown reasons historically prior to the OSS epoch
    // these have had periods replaced with '_id-'.
    return id.replace(/\./g, '_id-');
  }

  function renderEntities(levels) {
    $.each(levels, function (i, level) {
      $.each(level.nodes, function (j, node) {
        var depth = node.depth - 1;

        if (node.node_type != 'PIPELINE' && node.node_type != 'DUMMY') {
          node.originalId = node.id;
          node.id = (/\d/.test(node.id.charAt(0))) ? `a${node.id}` : node.id;
        }

        if (node.id != current) {
          if (node.node_type != 'PIPELINE' && node.node_type != 'DUMMY') {
            pipeline_gui = renderMaterialCommits(node);
            var current_material_class = node.originalId === current_material ? 'current' : '';
            var material_conflicts = node.view_type == 'WARNING' ? 'conflicts' : '';
            pipeline_gui += `<div id="${sanitizeVsmNodeId(node.id)}" class="vsm-entity material other-node ${node.node_type.toLowerCase()} ${current_material_class} ${material_conflicts}" style="`;
            pipeline_gui += `top:${((height * depth) + (50 * depth)) + 50}px; left:${((width * i) + (90 * i)) + 100}px"`;
            pipeline_gui += `data-material-name="${_.escape(node.name)}" data-fingerprint="${node.originalId}" data-level=${i}`;
            pipeline_gui += '>';
            pipeline_gui += renderScmEntity(node);

          } else {
            pipeline_gui = `<div id="${sanitizeVsmNodeId(node.id)}" class="vsm-entity other-node ${node.node_type.toLowerCase()}" style="`;
            pipeline_gui += `top:${((height * depth) + (50 * depth)) + 50}px; left:${((width * i) + (90 * i)) + 20}px"`;
            pipeline_gui += `data-pipeline-name="${node.id}" data-level=${i}`;
            pipeline_gui += '>';
          }
          isCurrent = false;
        } else {
          $(jContainer).find('.highlight').css({'left': (((width * i) + (90 * i)))});
          pipeline_gui = `<div id="${sanitizeVsmNodeId(node.id)}" class="
```

### Core Architecture Module: `server/src/main/webapp/WEB-INF/rails/webpack/helpers/json_utils.ts`
```
/*
 * Copyright Thoughtworks, Inc.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

import * as s from "helpers/string-plus";

export class JsonUtils {

  static toSnakeCasedObject(o: object): any {
    return JSON.parse(this.toSnakeCasedJSON(o));
  }

  static toSnakeCasedJSON(o: object): string {
    return JSON.stringify(o, s.snakeCaser);
  }

  static toCamelCasedObject(o: object): any {
    return JSON.parse(this.toCamelCasedJSON(o));
  }

  static toCamelCasedJSON(o: object): string {
    return JSON.stringify(o, s.camelCaser);
  }
}

```

### Core Architecture Module: `server/src/main/webapp/WEB-INF/rails/webpack/helpers/render_comment.ts`
```
/*
 * Copyright Thoughtworks, Inc.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
import _ from "lodash";
import {MaterialType} from "../models/materials/materials";

export type CommentServerFormat = 'html' | 'json' | 'raw';

export interface TrackingTool {
  regex: string;
  link: string;
}

// See legacy JS render at (app/assets/javascripts/vsm_renderer.js)
export function renderCommentToHtml(text: string, textType: CommentServerFormat, trackingTool?: TrackingTool) {
  switch (textType) {
    case "html":
      // Assume it is already escaped and safe to render directly as trusted
      return text;
    case "json":
      // We need to extract comment from json; then make it safe, possibly with tracking tool links
      return renderRawCommentToHtml(parseJsonCommentUnsafe(text), trackingTool);
    case "raw":
      // The default case; assume it is unsafe from server. If this is passed incorrectly, it'll lead to
      // double-escaping and bad rendering.
      return renderRawCommentToHtml(text, trackingTool);
  }
}

// Renders to safe HTML, assuming input is raw or json. Case-insensitive on materialType, since callers pass both
// the config type ("package") and the display type ("Package").
export function renderCommentToHtmlByType(text: string, materialType: MaterialType | string) {
  return renderCommentToHtml(text, materialType?.toLowerCase() === "package" ? "json" : "raw");
}

// Parses server comments assuming they are being returned raw. Does not make changes that affect style of rendering
// but does adapt the comment by material type.
export function parseRawCommentUnsafe(text: string, materialType: MaterialType) {
  return materialType === "package" ? parseJsonCommentUnsafe(text) : text;
}

// Extracts a package-material JSON comment envelope into human-readable *unescaped* plain text
// (COMMENT + trackback). Callers must escape the result before inserting as HTML (e.g. render it as mithril text,
// or pass it through renderRawCommentToHtml). Does not render the trackback as a link at this stage (unlike the legacy
// Rails and sprockets raw JS code).
function parseJsonCommentUnsafe(text: string) {
  try {
    const commentJSON   = JSON.parse(text);
    const trackbackURL  = commentJSON?.TRACKBACK_URL || "Not Provided";
    const packageOrigin = _.isEmpty(commentJSON.COMMENT) ? "" : `${commentJSON.COMMENT}\n`;
    return `${packageOrigin}Trackback: ${trackbackURL}`;
  } catch (e) {
    return text;
  }
}

function renderRawCommentToHtml(text: string, trackingTool?: TrackingTool) {
  if (!trackingTool || !trackingTool.regex) {
    return _.escape(text);
  } else {
    return renderRawCommentWithTrackingToolToHtml(text, trackingTool);
  }
}

function renderRawCommentWithTrackingToolToHtml(text: string, trackingTool: TrackingTool) {
  try {
    const regex              = new RegExp(trackingTool.regex);
    const linkIdFromGroup    = regexHasGroups();
    const commentStringParts = [];
    let matchResult          = text.match(regex);
    while (matchResult !== null) {
      commentStringParts.push(_.escape(text.substring(0, matchResult.index)));
      commentStringParts.push(toLink(matchResult, linkIdFromGroup));
      text        = text.substring(matchResult.index! + matchResult[0].length);
      matchResult = text.match(regex);
    }
    commentStringParts.push(_.escape(text));
    return commentStringParts.join("");
  } catch (e) {
    return _.escape(text);
  }

  function regexHasGroups() {
    return (new RegExp(`${trackingTool!.regex}|`)).exec("")!.length - 1 !== 0;
  }

  function toLink(matchResult: RegExpMatchArray, linkIdFromGroup: boolean) {
    const matchedWord = matchResult[0];
    const trackingId = firstMatchingGroup(matchResult);
    if (trackingId || !linkIdFromGroup) {
      const href = trackingTool!.link.replace("${ID}", encodeURIComponent(trackingId || matchedWord));
      return `<a href="${_.escape(href)}" target="story_tracker">${_.escape(matchedWord)}</a>`;
    } else {
      return _.escape(matchedWord);
    }
  }

  function firstMatchingGroup(matchResult: RegExpMatchArray) {
    for (let i = 1; i < matchResult.length; i++) {
      if (matchResult[i]) {
        return matchResult[i];
      }
    }
    return null;
  }
}

```

### Core Architecture Module: `server/src/main/webapp/WEB-INF/rails/webpack/helpers/utils.ts`
```
/*
 * Copyright Thoughtworks, Inc.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

import _ from "lodash";
import m from "mithril";

type Provider<T> = () => T;
type Predicate<T> = (v: T) => boolean;

export function showIf(condition: boolean, content: () => m.Children) {
  if (condition) {
    return content();
  }
}

/**
 * Wraps a set of providers as a single provider of the same type. The resultant provider will lazily
 * evaluate each provider within, testing each provider output against a specified criterion/predicate
 * and return the first output that passes. If none pass after all wrapped providers are exhausted, the
 * last output is returned as the final value. This is similar to a find first operation that operates
 * on the output of each provider rather than on the provider itself.
 *
 * This requires at least one provider, specified as the param `initial`
 *
 * @param criterion the predicate to test for the first acceptable output
 * @param initial the first provider
 * @param subsequent any subsequent providers (optional)
 *
 * @returns a provider that returns the first acceptable value of the wrapped providers
 */
export function cascading<T>(criterion: Predicate<T>, initial: Provider<T>, ...subsequent: Array<Provider<T>>): Provider<T> {
  return () => {
    let val = initial();
    for (let i = 0, len = subsequent.length; !criterion(val) && i < len; i++) {
      val = subsequent[i]();
    }
    return val;
  };
}

/**
 * Executes transforms in series on an input and returns the final result. The output of each transform.
 * The typings constructed such that the result type matches the input type, but this will theoretically
 * work if you want to transform into another type as well, so long as each transform's input matches its
 * prior sibling's output type. You may have to trick typescript into skipping the typechecks of your
 * transforms and output, though.
 *
 * @param input the initial value
 * @param transforms the set of transformers
 *
 * @returns the value after all transforms are applied in order
 */
export function pipeline<T>(input: T, ...transforms: Array<(v: T) => T>): T {
  return _.reduce(transforms, (memo, f) => f(memo), input);
}

```

### Core Architecture Module: `server/src/main/webapp/WEB-INF/rails/webpack/models/shared/job_state.ts`
```
/*
 * Copyright Thoughtworks, Inc.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

// mirror of Java's JobState
export type JobState = 'Unknown' |
  'Scheduled' |
  'Assigned' |
  'Preparing' |
  'Building' |
  'Completing' |
  'Completed' |
  'Discontinued' |
  'Rescheduled' |
  'Paused' |
  'Waiting';

```

### Core Architecture Module: `server/src/main/webapp/WEB-INF/rails/webpack/models/shared/job_state_transition.ts`
```
/*
 * Copyright Thoughtworks, Inc.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

import {JobState} from "./job_state";

export interface JobStateTransitionJSON {
  state: JobState;
  state_change_time: number | string;
}

```

### Core Architecture Module: `server/src/main/webapp/WEB-INF/rails/webpack/models/tri_state_checkbox/index.ts`
```
/*
 * Copyright Thoughtworks, Inc.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
export enum TristateState {
  on, off, indeterminate
}

export class TriStateCheckbox {
  private readonly initialState: TristateState;
  private currentState: TristateState;
  private disabled: boolean;

  constructor(initialState: TristateState = TristateState.indeterminate, disabled = false) {
    this.initialState = initialState;
    this.currentState = initialState;
    this.disabled = disabled;
  }

  click() {
    if (this.initialState === TristateState.indeterminate) {
      // cycle through all states
      this.currentState = (this.currentState + 1) % 3;
    } else {
      if (this.currentState === TristateState.off) {
        this.currentState = TristateState.on;
      } else {
        this.currentState = TristateState.off;
      }
    }
  }

  isChecked() {
    return this.currentState === TristateState.on;
  }

  isIndeterminate() {
    return this.currentState === TristateState.indeterminate;
  }

  isUnchecked() {
    return this.currentState === TristateState.off;
  }

  ischanged() {
    return this.initialState !== this.currentState;
  }

  state() {
    return TristateState[this.currentState];
  }

  isDisabled(): boolean {
    return this.disabled;
  }
}

```

### Core Architecture Module: `server/src/main/webapp/WEB-INF/rails/webpack/views/dashboard/comment_render_widget.tsx`
```
/*
 * Copyright Thoughtworks, Inc.
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
import {CommentServerFormat, renderCommentToHtml, TrackingTool} from "helpers/render_comment";
import {MithrilViewComponent} from "jsx/mithril-component";
import m from "mithril";

export interface Attrs {
  text: string;
  textType?: CommentServerFormat; // defaults to 'raw' (server-provided, unrendered text)
  trackingTool: TrackingTool;
}

export class CommentRenderWidget extends MithrilViewComponent<Attrs> {
  view(vnode: m.Vnode<Attrs>) {
    const text         = vnode.attrs.text;
    const textType     = vnode.attrs.textType || 'raw';
    const trackingTool = vnode.attrs.trackingTool;

    return (<div class="item comment"><p>{m.trust(renderCommentToHtml(text, textType, trackingTool))}</p></div>);
  }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #13397** (2025-01-08): **Stage Overview Modal not Loading on VSM Page When Pipeline Name Contains a `.`**
  *Symptoms*: ##### Issue Type  - Bug Report  ##### Summary  When clicking on the coloured bar that represents the state of a stage on the value stream map (VSM) page, no stage summary modal is shown.  ##### Environment  ###### Basic environment details * Go Version: `24.4.0` * JAVA Version: `21.0.5` * OS: `Linux 6.8.0-48-generic (Ubuntu 24.04.1 LTS), Linux 5.15.153.1-microsoft-standard-WSL2 (Docker container)` * Browser vendor and version (if relevant): `Brave v1.73.104, Firefox v133.0.3, Chrome v131.0.6778.205`  ###### Additional Environment Details In all cases there are no "natural" pipelines; all pipelines in the instances are pulled from (a) config repo(s). Specifically, we are using the YAML plugin. Additionally, each affected instance uses the AWS secrets manager plugin for providing the password for the config repo(s).  It seems unlikely that these details are relevant, but I am including them just in case.  ##### Steps to Reproduce  <!--- Provide a link to a live example, or an unambiguous set of steps to --> <!--- reproduce this bug include code to reproduce, if relevant --> 1. Visit the VSM page for any pipeline or material (e.g., https://gocd.server.url/go/pipelines/value_stream_map/MyFavouritePipeline/1). 2. Click on the coloured bar that represents the state of any stage in any pipeline in the VSM.   ##### Expected Results Stage overview modal should open.  ##### Actual Results Browser is redirected to an empty anchor (e.g., https://gocd.serv

- **Issue #13214** (2024-10-31): **Starting up GoCD 24.3.0 can take hours because of stuck database migration**
  *Symptoms*: ##### Issue Type  Bug Report  ##### Summary  When (re-)starting GoCD, `DatabaseMigrator` takes 9 – 14 hours without apparent CPU or database activity. There are no log messages showing any issues. Next message is “Database upgrade completed successfully”.  ##### Environment  * Oracle Linux 8.10 * H2DB, DB size ~ 2 GB  ###### Basic environment details  * Go Version: `24.3.0 (19261-3d8bed12557f0b310a4bce58f076abbfc2841ae9)` * JAVA Version: `17.0.13` * OS: `Linux 4.18.0-553.22.1.el8_10.x86_64`  ##### Expected Results GoCD should restart quickly.  ##### Actual Results It takes 9 – 14 hours.  ##### Our Research Results A colleague found a [bug ticket](https://github.com/liquibase/liquibase/issues/6178) in Liquibase's Github project. Short summary, details in the linked ticket: * Apache Common changed random string generation, which now uses `/dev/random`. * Therefore Liquibase's update mechanism depends on entropy available in `/dev/random`, which is quickly drained. * GoCD startup hangs without CPU, network or database load waiting for entropy to come available. * I verified that by watching `/proc/sys/kernel/random/entropy_avail` while starting GoCD. * Installing and activating [haveged](https://github.com/jirka-h/haveged) (while GoCD hung on startup) refilled the entropy pool and the database upgrade finished within seconds.  ##### Possible Fix Liquibase fixed that in [PR 6179](https://github.com/liquibase/liquibase/pull/6179). This is already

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

### Incident Patch 1: `eb19b3cc` (2027-01-01)
**Commit Message**: chore: drop building Ubuntu 22.04 agent images

It's time. Builds keep failing due to libc issues, wastes too much of my time, and EOL is soon.

**File**: `buildSrc/src/main/groovy/com/thoughtworks/go/build/docker/Distro.groovy` (modified, +0/-1)
```diff
@@ -189,7 +189,6 @@ enum Distro implements DistroBehavior {
     @Override
     List<DistroVersion> getSupportedVersions() {
       [ // See https://endoflife.date/ubuntu "Maintenance & Security Support"
-        new DistroVersion(version: '22.04', releaseName: '22.04', eolDate: parseDate('2027-04-01')),
         new DistroVersion(version: '24.04', releaseName: '24.04', eolDate: parseDate('2029-05-31')),
         new DistroVersion(version: '26.04', releaseName: '26.04', eolDate: parseDate('2031-05-31')),
       ]
```

---

### Incident Patch 2: `b1bfd85e` (2027-01-01)
**Commit Message**: build: stop packaging nokogiri with the server (#14970)

Co-authored-by: Claude Code <[REDACTED_EMAIL]>

**File**: `build-platform/dependency-check-suppress.xml` (modified, +8/-30)
```diff
@@ -426,41 +426,19 @@
     <vulnerabilityName regex="true">.*</vulnerabilityName>
   </suppress>
 
-  <suppress>
-    <notes><![CDATA[
-    Suppress false positives from nokogiri-java via embedded xercesImpl-2.12.2.jar which claim something specify to JBoss
-    at https://nvd.nist.gov/vuln/detail/CVE-2017-7503 and a somewhat vaguely defined possible threading deadlock at
-    https://nvd.nist.gov/vuln/detail/CVE-2017-10355 that doesn't appear to be legitimately tagged or exploitable based
-    on conversation at https://github.com/dependency-check/DependencyCheck/issues/4614
-    ]]></notes>
-    <packageUrl regex="true">^pkg:maven/xerces/xercesImpl@.*$</packageUrl>
-    <cve>CVE-2017-7503</cve>
-    <cve>CVE-2017-10355</cve>
-  </suppress>
-  <suppress>
+  <suppress base="true"> <!-- base avoids failing the build as unused when there are no current issues -->
     <notes><![CDATA[
-    Suppress false positives from nokogiri-java via embedded neko-htmlunit-2.63.0.jar pending https://github.com/sparklemotion/nokogiri/issues/2565
-    and corresponding release of nokogiri. The issues highlighted here appear to affect only htmlunit, not neko-htmlunit however
-    due to them sharing a CPE are grouped here. https://github.com/dependency-check/DependencyCheck/issues/5656#issuecomment-1846504862 has
-    an assessment so GoCD is not believed to be affected by the suppressed CVEs, even if it did use nokogiri via JRuby to parse malicious HTML
-    which it is understood it does not.
+    Nokogiri is only used by tests and is not packaged with GoCD, but remains in Gemfile.lock as a dependency of actionpack
     ]]></notes>
-    <packageUrl regex="true">^pkg:maven/net\.sourceforge\.htmlunit/neko-htmlunit@.*$</packageUrl>
-    <cve>CVE-2023-2798</cve>
-    <cve>CVE-2023-26119</cve>
-    <cve>CVE-2023-49093</cve>
-    <cve>CVE-2024-23635</cve>
-    <cve>CVE-2026-104828</cve>
+    <packageUrl regex="true">^pkg:gem/nokogiri@.*$</packageUrl>
+    <vulnerabilityName regex="true">.*</vulnerabilityName>
   </suppress>
-  <suppress>
+  <suppress base="true"> <!-- base avoids failing the build as unused when there are no current issues -->
     <notes><![CDATA[
-    Suppress false positives from nokogiri-java via embedded xalan and xalan's embedded BCEL. We do not rely on Nokogiri to do any XSLT
-    transforms via Ruby code. xalan-2.7.3.jar (shaded: org.apache.bcel:bcel:6.7.0)
+    Suppress issues in jars embedded within Nokogiri, which is not packaged with GoCD (see above)
     ]]></notes>
-    <packageUrl regex="true">^pkg:maven/org\.apache\.bcel/bcel@.*$</packageUrl>
-    <cve>CVE-2026-94114</cve>
-    <cve>CVE-2026-105111</cve>
-    <cve>CVE-2026-138277</cve>
+    <filePath regex="true">^.*/gems/nokogiri-[^/]+/.*$</filePath>
+    <vulnerabilityName regex="true">.*</vulnerabilityName>
   </suppress>
 
   <suppress>
```

**File**: `server/build.gradle` (modified, +1/-0)
```diff
@@ -504,6 +504,7 @@ def configureWar = tasks.register('configureWar') {
       exclude("**/rails/gems/jruby/*/bin/")
       exclude("**/rails/gems/jruby/*/bundler/")
       exclude("**/rails/gems/jruby/*/cache/")
+      exclude("**/rails/gems/jruby/*/gems/nokogiri-*/") // Only used by tests, but Bundler requires its gemspec for actionpack
       new JsonSlurper().parse(findGemsToNotPack.outputs.files.singleFile).each { gem ->
         theSpec.exclude("**/rails/gems/jruby/*/gems/${gem}")
         theSpec.exclude("**/rails/gems/jruby/*/specifications/${gem}.gemspec")
```

**File**: `server/src/main/webapp/WEB-INF/rails/.bundle/vendor/rails-html-sanitizer-stub/lib/rails-html-sanitizer.rb` (added, +26/-0)
```diff
@@ -0,0 +1,26 @@
+#
+# Copyright Thoughtworks, Inc.
+#
+# Licensed under the Apache License, Version 2.0 (the "License");
+# you may not use this file except in compliance with the License.
+# You may obtain a copy of the License at
+#
+#     http://www.apache.org/licenses/LICENSE-2.0
+#
+# Unless required by applicable law or agreed to in writing, software
+# distributed under the License is distributed on an "AS IS" BASIS,
+# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+# See the License for the specific language governing permissions and
+# limitations under the License.
+#
+
+module Rails
+  module HTML
+    class Sanitizer
+      def self.best_supported_vendor
+        self
+      end
+    end
+  end
+  HTML4 = HTML
+end
```

**File**: `server/src/main/webapp/WEB-INF/rails/.bundle/vendor/rails-html-sanitizer-stub/rails-html-sanitizer.gemspec` (added, +28/-0)
```diff
@@ -0,0 +1,28 @@
+#
+# Copyright Thoughtworks, Inc.
+#
+# Licensed under the Apache License, Version 2.0 (the "License");
+# you may not use this file except in compliance with the License.
+# You may obtain a copy of the License at
+#
+#     http://www.apache.org/licenses/LICENSE-2.0
+#
+# Unless required by applicable law or agreed to in writing, software
+# distributed under the License is distributed on an "AS IS" BASIS,
+# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+# See the License for the specific language governing permissions and
+# limitations under the License.
+#
+
+Gem::Specification.new do |s|
+  s.name     = 'rails-html-sanitizer'
+  s.version  = '1.99.0'
+  s.summary  = 'Stubbed rails-html-sanitizer gem used to satisfy actionpack/actionview dependencies'
+  s.authors  = ['GoCD Team']
+  s.email    = ['go-cd-dev@googlegroups.com']
+  s.homepage = "https://github.com/gocd/gocd"
+  s.licenses = ["Apache-2.0"]
+
+  s.files         = ['lib/rails-html-sanitizer.rb']
+  s.require_paths = ['lib']
+end
```

**File**: `server/src/main/webapp/WEB-INF/rails/Gemfile` (modified, +1/-0)
```diff
@@ -6,6 +6,7 @@ platforms :jruby do
 
   gem 'railties', RAILS_VERSION
   gem 'irb', path: '.bundle/vendor/irb-stub', require: false # Stub 'irb' from railties; since we should not need it.
+  gem 'rails-html-sanitizer', path: '.bundle/vendor/rails-html-sanitizer-stub', require: false # Stub to avoid loofah/nokogiri; since we do not use `sanitize` helpers.
   gem 'activesupport', RAILS_VERSION
   gem 'actionpack', RAILS_VERSION
   gem 'actionview', RAILS_VERSION
```

**File**: `server/src/main/webapp/WEB-INF/rails/Gemfile.lock` (modified, +7/-10)
```diff
@@ -3,6 +3,11 @@ PATH
   specs:
     irb (1.99.0)
 
+PATH
+  remote: .bundle/vendor/rails-html-sanitizer-stub
+  specs:
+    rails-html-sanitizer (1.99.0)
+
 GEM
   remote: https://rubygems.org/
   specs:
@@ -52,7 +57,6 @@ GEM
       xpath (~> 3.2)
     concurrent-ruby (1.3.8)
     connection_pool (3.0.3)
-    crass (1.0.10)
     dartsass-sprockets (3.2.1)
       railties (>= 4.0.0)
       sassc-embedded (~> 1.80.1)
@@ -77,9 +81,6 @@ GEM
     json (3.3.2)
     json (3.3.2-java)
     logger (1.7.0)
-    loofah (2.25.3)
-      crass (~> 1.0.2)
-      nokogiri (>= 1.19.5)
     matrix (0.4.3)
     mini_mime (1.1.5)
     minitest (5.27.0)
@@ -106,9 +107,6 @@ GEM
       activesupport (>= 5.0.0)
       minitest
       nokogiri (>= 1.6)
-    rails-html-sanitizer (1.7.2)
-      loofah (~> 2.25, >= 2.25.3)
-      nokogiri (>= 1.15.7, != 1.16.7, != 1.16.6, != 1.16.5, != 1.16.4, != 1.16.3, != 1.16.2, != 1.16.1, != 1.16.0.rc1, != 1.16.0)
     railties (8.1.4.1)
       actionpack (= 8.1.4.1)
       activesupport (= 8.1.4.1)
@@ -182,6 +180,7 @@ DEPENDENCIES
   irb!
   minitest (< 6)
   rails-controller-testing
+  rails-html-sanitizer!
   railties (~> 8.1.0)
   rspec-rails
   rspec_junit_formatter
@@ -200,7 +199,6 @@ CHECKSUMS
   capybara (3.40.0) sha256=42dba720578ea1ca65fd7a41d163dd368502c191804558f6e0f71b391054aeef
   concurrent-ruby (1.3.8) sha256=b2f1be836e968ccc78ccfce277ea79c72a88633f22306782c16ff23fb415d1e1
   connection_pool (3.0.3) sha256=e0f8ee3ee0039396753e06e8a2dde0ef028e40f7df29e97f57da7577c489cb5e
-  crass (1.0.10) sha256=2265b74cc2ed5ebce23a0253fc51041ed37049bd48ad9669d330fd1b036306f1
   dartsass-sprockets (3.2.1) sha256=5163c59d155bfb834e2554bec00e2ff9ab97ad3ea82545cbacf650cf0469f3c3
   diff-lcs (1.6.2) sha256=9ae0d2cba7d4df3075fe8cd8602a8604993efc0dfa934cff568969efb1909962
   drb (2.3.2) sha256=14c535ddc25c0a3eebace5b61d30697bd55762d6accf53fa95bca18109e318ef
@@ -214,7 +212,6 @@ CHECKSUMS
   json (3.3.2) sha256=c0bb984ea82012f44b89384d10769b0898030c1068acc5f1cd1b4f2d7ff17759
   json (3.3.2-java) sha256=cb1441ff39f3cf94715ace7b8413f87a2c2e9273cb709f5686c11138162b28bb
   logger (1.7.0) sha256=196edec7cc44b66cfb40f9755ce11b392f21f7967696af15d274dde7edff0203
-  loofah (2.25.3) sha256=545f14eef0cc2a7de80df560530d593232b7c07e515c5c4e37532d9cb5b0185c
   matrix (0.4.3) sha256=a0d5ab7ddcc1973ff690ab361b67f359acbb16958d1dc072b8b956a286564c5b
   mini_mime (1.1.5) sha256=8681b7e2e4215f2a159f9400b5816d85e9d8c6c6b491e96a12797e798f8bccef
   minitest (5.27.0) sha256=2d3b17f8a36fe7801c1adcffdbc38233b938eb0b4966e97a6739055a45fa77d5
@@ -229,7 +226,7 @@ CHECKSUMS
   rackup (2.3.1) sha256=6c79c26753778e90983761d677a48937ee3192b3ffef6bc963c0950f94688868
   rails-controller-testing (1.0.5) sha256=741448db59366073e86fc965ba403f881c636b79a2c39a48d0486f2607182e94
   rails-dom-testing (2.3.0) sha256=8acc7953a7b911ca44588bf08737bc16719f431a1cc3091a292bca7317925c1d
-  rails-html-sanitizer (1.7.2) sha256=a21ef45b7a6639fc8e2282473c547514cb86ae271616162a946bf89148fa2424
+  rails-html-sanitizer (1.99.0)
   railties (8.1.4.1) sha256=ff2ef4b5a62cbc89811f88be11c776e2ed71b14dd012eae6a494d37994aa9782
   rake (13.4.2) sha256=cb825b2bd5f1f8e91ca37bddb4b9aaf345551b4731da62949be002fa89283701
   regexp_parser (2.14.0) sha256=60e5a6d8b164c8d679f4526682ebcba51d6c8e2cd0f372d2999885d46704c476
```

---

### Incident Patch 3: `ee0f4615` (2027-01-01)
**Commit Message**: fix: log out deleted users consistently (#14969)

* fix: log out deleted users consistently

Co-Authored-By: Claude Code <[REDACTED_EMAIL]>

* refactor: return Optional when finding users rather than NullUser or null

Co-Authored-By: Claude Code <[REDACTED_EMAIL]>

* refactor: let UserService handle users which don't exist

Co-Authored-By: Claude Code <[REDACTED_EMAIL]>

* refactor: clarify name of enabled user

Co-Authored-By: Claude Code <[REDACTED_EMAIL]>

* refactor: use Optionals in a functional style

Co-Authored-By: Claude Code <[REDACTED_EMAIL]>

* test: use AssertJ assertions for Optional users

Co-Authored-By: Claude Code <[REDACTED_EMAIL]>

* refactor: return early when user is missing or disabled

Co-Authored-By: Claude Code <[REDACTED_EMAIL]>

---------

Co-authored-by: Claude Code <[REDACTED_EMAIL]>

**File**: `api/api-notification-filter-v2/src/main/java/com/thoughtworks/go/apiv2/notificationfilter/NotificationFilterControllerV2.java` (modified, +8/-4)
```diff
@@ -93,8 +93,7 @@ public void setupRoutes(GlobalExceptionMapper exceptionMapper) {
     }
 
     public String index(Request request, Response response) throws IOException {
-        User user = userService.findUserByName(currentUsernameString());
-        List<NotificationFilter> notificationFilters = user.getNotificationFilters();
+        List<NotificationFilter> notificationFilters = currentUserFilters();
 
         return writerForTopLevelObject(request, response, writer -> NotificationFiltersRepresenter.toJSON(writer, notificationFilters));
     }
@@ -154,8 +153,7 @@ public EntityType getEntityType() {
 
     @Override
     public NotificationFilter doFetchEntityFromConfig(String id) {
-        return userService.findUserByName(currentUsernameString())
-            .getNotificationFilters()
+        return currentUserFilters()
             .stream()
             .filter(filter -> parseIdToLong(id) == filter.getId())
             .findFirst()
@@ -181,6 +179,12 @@ private long parseIdToLong(String id) {
         }
     }
 
+    private List<NotificationFilter> currentUserFilters() {
+        return userService.findUserByNameOptional(currentUsernameString())
+            .map(User::getNotificationFilters)
+            .orElse(List.of());
+    }
+
     private void canConfigureNotificationFilters(Request request, Response response) {
         if (!goConfigService.isSmtpEnabled()) {
             throw new BadRequestException("SMTP settings are currently not configured. Ask your administrator to configure SMTP settings.");
```

**File**: `api/api-notification-filter-v2/src/test/groovy/com/thoughtworks/go/apiv2/notificationfilter/NotificationFilterControllerV2Test.groovy` (modified, +6/-6)
```diff
@@ -91,7 +91,7 @@ class NotificationFilterControllerV2Test implements SecurityServiceTrait, Contro
       def filterTwo = new NotificationFilter("up43", "Stage_2", StageEvent.Fails, false)
       filterTwo.setId(201L)
       def notificationFilters = List.of(filterOne, filterTwo)
-      when(userService.findUserByName(currentUsernameString())).thenReturn(user)
+      when(userService.findUserByNameOptional(currentUsernameString())).thenReturn(Optional.of(user))
       when(user.getNotificationFilters()).thenReturn(notificationFilters)
 
       getWithApiHeader(controller.controllerBasePath())
@@ -105,7 +105,7 @@ class NotificationFilterControllerV2Test implements SecurityServiceTrait, Contro
     void 'should not error out when SMTP is not configured'() {
       def user = mock(User)
       when(goConfigService.isSmtpEnabled()).thenReturn(false)
-      when(userService.findUserByName(currentUsernameString())).thenReturn(user)
+      when(userService.findUserByNameOptional(currentUsernameString())).thenReturn(Optional.of(user))
       when(user.getNotificationFilters()).thenReturn([])
 
       getWithApiHeader(controller.controllerBasePath())
@@ -147,7 +147,7 @@ class NotificationFilterControllerV2Test implements SecurityServiceTrait, Contro
       def filterTwo = new NotificationFilter("up43", "Stage_2", StageEvent.Fails, false)
       filterTwo.setId(201L)
       def notificationFilters = List.of(filterOne, filterTwo)
-      when(userService.findUserByName(currentUsernameString())).thenReturn(user)
+      when(userService.findUserByNameOptional(currentUsernameString())).thenReturn(Optional.of(user))
       when(user.getNotificationFilters()).thenReturn(notificationFilters)
 
       getWithApiHeader(controller.controllerPath(200))
@@ -165,7 +165,7 @@ class NotificationFilterControllerV2Test implements SecurityServiceTrait, Contro
       def filterTwo = new NotificationFilter("up43", "Stage_2", StageEvent.Fails, false)
       filterTwo.setId(201L)
       def notificationFilters = List.of(filterOne, filterTwo)
-      when(userService.findUserByName(currentUsernameString())).thenReturn(user)
+      when(userService.findUserByNameOptional(currentUsernameString())).thenReturn(Optional.of(user))
       when(user.getNotificationFilters()).thenReturn(notificationFilters)
 
       getWithApiHeader(controller.controllerPath(202))
@@ -183,7 +183,7 @@ class NotificationFilterControllerV2Test implements SecurityServiceTrait, Contro
       def filterTwo = new NotificationFilter("up43", "Stage_2", StageEvent.Fails, false)
       filterTwo.setId(201L)
       def notificationFilters = List.of(filterOne, filterTwo)
-      when(userService.findUserByName(currentUsernameString())).thenReturn(user)
+      when(userService.findUserByNameOptional(currentUsernameString())).thenReturn(Optional.of(user))
       when(user.getNotificationFilters()).thenReturn(notificationFilters)
       when(goConfigService.isSmtpEnabled()).thenReturn(false)
 
@@ -459,7 +459,7 @@ class NotificationFilterControllerV2Test implements SecurityServiceTrait, Contro
     @Test
     void 'should not error out when SMTP is not configured'() {
       def user = mock(User)
-      when(userService.findUserByName(currentUsernameString())).thenReturn(user)
+      when(userService.findUserByNameOptional(currentUsernameString())).thenReturn(Optional.of(user))
       when(goConfigService.isSmtpEnabled()).thenReturn(false)
 
       deleteWithApiHeader(controller.controllerPath(100))
```

**File**: `api/api-users-v3/src/main/java/com/thoughtworks/go/apiv3/users/UsersControllerV3.java` (modified, +1/-11)
```diff
@@ -26,9 +26,6 @@
 import com.thoughtworks.go.apiv3.users.representers.UserRepresenter;
 import com.thoughtworks.go.apiv3.users.representers.UsersRepresenter;
 import com.thoughtworks.go.config.RolesConfig;
-import com.thoughtworks.go.config.exceptions.EntityType;
-import com.thoughtworks.go.config.exceptions.RecordNotFoundException;
-import com.thoughtworks.go.domain.NullUser;
 import com.thoughtworks.go.domain.User;
 import com.thoughtworks.go.server.domain.Username;
 import com.thoughtworks.go.server.service.RoleConfigService;
@@ -108,10 +105,6 @@ public String show(Request req, Response res) throws IOException {
         String loginName = req.params("login_name");
         User user = userService.findUserByName(loginName);
 
-        if (user.equals(new NullUser())) {
-            throw new RecordNotFoundException(EntityType.User, loginName);
-        }
-
         UserToRepresent toRepresent = getUserToRepresent(user, roleConfigService.getRolesForUser(List.of(user.getUsername())));
         return writerForTopLevelObject(req, res, writer -> UserRepresenter.toJSON(writer, toRepresent));
     }
@@ -120,7 +113,7 @@ public String create(Request req, Response res) throws IOException {
         HttpLocalizedOperationResult result = new HttpLocalizedOperationResult();
         User user = buildUserEntityFromRequestBody(req, false);
 
-        if (!userService.findUserByName(user.getName()).equals(new NullUser())) {
+        if (userService.findUserByNameOptional(user.getName()).isPresent()) {
             throw haltBecauseEntityAlreadyExists(jsonWriter(user, new HashMap<>()), "User", user.getName());
         }
 
@@ -134,9 +127,6 @@ public String patchUser(Request req, Response res) throws IOException {
         User userFromRequest = buildUserEntityFromRequestBody(req, true);
 
         User existingUser = userService.findUserByName(username);
-        if (existingUser.equals(new NullUser())) {
-            throw new RecordNotFoundException(EntityType.User, username);
-        }
 
         if (isRenameAttempted(req, userFromRequest)) {
             throw haltBecauseRenameOfEntityIsNotSupported("User");
```

**File**: `api/api-users-v3/src/test/groovy/com/thoughtworks/go/apiv3/users/UsersControllerV3Test.groovy` (modified, +6/-6)
```diff
@@ -15,13 +15,14 @@
  */
 package com.thoughtworks.go.apiv3.users
 
+import com.thoughtworks.go.config.exceptions.EntityType
+import com.thoughtworks.go.config.exceptions.RecordNotFoundException
 import com.thoughtworks.go.api.SecurityTestTrait
 import com.thoughtworks.go.api.spring.ApiAuthorizationHelper
 import com.thoughtworks.go.apiv3.users.model.UserToRepresent
 import com.thoughtworks.go.apiv3.users.representers.UserRepresenter
 import com.thoughtworks.go.apiv3.users.representers.UsersRepresenter
 import com.thoughtworks.go.config.RolesConfig
-import com.thoughtworks.go.domain.NullUser
 import com.thoughtworks.go.domain.User
 import com.thoughtworks.go.helper.UsersMother
 import com.thoughtworks.go.i18n.LocalizedMessage
@@ -174,9 +175,8 @@ class UsersControllerV3Test implements SecurityServiceTrait, ControllerTrait<Use
         def expectedUser = new User(username)
         expectedUser.setDisplayName(username)
 
-        when(userService.findUserByName(username))
-          .thenReturn(new NullUser())
-          .thenReturn(expectedUser)
+        when(userService.findUserByNameOptional(username)).thenReturn(Optional.empty())
+        when(userService.findUserByName(username)).thenReturn(expectedUser)
 
         postWithApiHeader(controller.controllerPath(), jsonPayload)
 
@@ -195,7 +195,7 @@ class UsersControllerV3Test implements SecurityServiceTrait, ControllerTrait<Use
         login_name: username
       ]
 
-      when(userService.findUserByName(username)).thenReturn(new User(username))
+      when(userService.findUserByNameOptional(username)).thenReturn(Optional.of(new User(username)))
 
       postWithApiHeader(controller.controllerPath(), jsonPayload)
 
@@ -269,7 +269,7 @@ class UsersControllerV3Test implements SecurityServiceTrait, ControllerTrait<Use
         login_name: "new-username"
       ]
 
-      when(userService.findUserByName(username)).thenReturn(new NullUser())
+      when(userService.findUserByName(username)).thenThrow(new RecordNotFoundException(EntityType.User, username))
       patchWithApiHeader(controller.controllerPath(username), jsonPayload)
 
       assertThatResponse()
```

**File**: `server/src/main/java/com/thoughtworks/go/domain/NullUser.java` (removed, +0/-23)
```diff
@@ -1,23 +0,0 @@
-/*
- * Copyright Thoughtworks, Inc.
- *
- * Licensed under the Apache License, Version 2.0 (the "License");
- * you may not use this file except in compliance with the License.
- * You may obtain a copy of the License at
- *
- *     http://www.apache.org/licenses/LICENSE-2.0
- *
- * Unless required by applicable law or agreed to in writing, software
- * distributed under the License is distributed on an "AS IS" BASIS,
- * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
- * See the License for the specific language governing permissions and
- * limitations under the License.
- */
-package com.thoughtworks.go.domain;
-
-public class NullUser extends User {
-    public NullUser() {
-        super("", "", "", false);
-    }
-
-}
```

**File**: `server/src/main/java/com/thoughtworks/go/server/caching/GoCache.java` (modified, +1/-10)
```diff
@@ -15,7 +15,6 @@
  */
 package com.thoughtworks.go.server.caching;
 
-import com.thoughtworks.go.domain.NullUser;
 import com.thoughtworks.go.domain.PersistentObject;
 import com.thoughtworks.go.server.transaction.TransactionSynchronizationManager;
 import net.sf.ehcache.Ehcache;
@@ -101,22 +100,14 @@ public List<String> getKeys() {
     }
 
     private void logUnsavedPersistentObjectInteraction(Object value, String message) {
-        if (value instanceof PersistentObject persistent && isMissingId(persistent)) {
+        if (value instanceof PersistentObject persistent && !persistent.hasId()) {
             String msg = String.format(message, persistent);
             IllegalStateException exception = new IllegalStateException();
             LOGGER.error(msg, exception);
             throw bomb(msg, exception);
         }
     }
 
-    private boolean isMissingId(PersistentObject persistentObject) {
-        return !persistentObject.hasId() && !isNullObject(persistentObject);
-    }
-
-    private static boolean isNullObject(PersistentObject persistentObject) {
-        return NullUser.class == persistentObject.getClass();
-    }
-
     public <T> T get(String key) {
         if (doNotServeForTransaction()) {
             return null;
```

**File**: `server/src/main/java/com/thoughtworks/go/server/dao/UserDao.java` (modified, +3/-2)
```diff
@@ -19,11 +19,12 @@
 import com.thoughtworks.go.domain.Users;
 
 import java.util.List;
+import java.util.Optional;
 
 public interface UserDao {
     void saveOrUpdate(User user);
 
-    User findUser(String name);
+    Optional<User> findUser(String name);
 
     Users findNotificationSubscribingUsers();
 
@@ -35,7 +36,7 @@ public interface UserDao {
 
     List<User> enabledUsers();
 
-    User load(long id);
+    Optional<User> load(long id);
 
     boolean deleteUser(String username, String byWhom);
 
```

**File**: `server/src/main/java/com/thoughtworks/go/server/dao/UserSqlMapDao.java` (modified, +9/-15)
```diff
@@ -17,7 +17,6 @@
 
 import com.thoughtworks.go.config.exceptions.EntityType;
 import com.thoughtworks.go.config.exceptions.RecordNotFoundException;
-import com.thoughtworks.go.domain.NullUser;
 import com.thoughtworks.go.domain.User;
 import com.thoughtworks.go.domain.Users;
 import com.thoughtworks.go.server.exceptions.UserEnabledException;
@@ -33,6 +32,7 @@
 
 import java.util.ArrayList;
 import java.util.List;
+import java.util.Optional;
 
 import static org.apache.commons.lang3.StringUtils.isBlank;
 import static org.hibernate.criterion.Restrictions.*;
@@ -65,14 +65,11 @@ protected void doInTransactionWithoutResult(TransactionStatus status) {
     }
 
     @Override
-    public User findUser(final String userName) {
-        return transactionTemplate.execute(transactionStatus -> {
-            User user = (User) sessionFactory.getCurrentSession()
-                .createCriteria(User.class)
-                .add(eq("name", userName))
-                .setCacheable(true).uniqueResult();
-            return user == null ? new NullUser() : user;
-        });
+    public Optional<User> findUser(final String userName) {
+        return Optional.ofNullable((User) transactionTemplate.execute(transactionStatus -> sessionFactory.getCurrentSession()
+            .createCriteria(User.class)
+            .add(eq("name", userName))
+            .setCacheable(true).uniqueResult()));
     }
 
     @SuppressWarnings("unchecked")
@@ -121,17 +118,14 @@ public List<User> enabledUsers() {
     }
 
     @Override
-    public User load(final long id) {
-        return (User) transactionTemplate.execute(transactionStatus -> sessionFactory.getCurrentSession().get(User.class, id));
+    public Optional<User> load(final long id) {
+        return Optional.ofNullable((User) transactionTemplate.execute(transactionStatus -> sessionFactory.getCurrentSession().get(User.class, id)));
     }
 
     @Override
     public boolean deleteUser(final String username, String byWhom) {
         return transactionTemplate.execute(status -> {
-            User user = findUser(username);
-            if (user instanceof NullUser) {
-                throw new RecordNotFoundException(EntityType.User, username);
-            }
+            User user = findUser(username).orElseThrow(() -> new RecordNotFoundException(EntityType.User, username));
             if (user.isEnabled()) {
                 throw new UserEnabledException();
             }
```

#### Recent Merged Pull Requests:
- **PR #14970** (2027-01-01): build: stop packaging nokogiri with the server (@chadlwilson)
- **PR #14969** (2027-01-01): fix: log out deleted users consistently (@chadlwilson)
- **PR #14968** (2027-01-01): build(deps): upgrade JRuby to 10.1.3.1 / Ruby 4.0 (@chadlwilson)
- **PR #14966** (2026-12-31): [post-release] Bump up GoCD Version to 27.1.0 (@gocd-ci-user)
- **PR #14964** (2026-12-31): test: wait for all schedule checks to finish when auto-scheduling pipelines (@chadlwilson)
- **PR #14963** (2026-12-31): fix: keep Perforce checkouts within their working directory (@chadlwilson)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
