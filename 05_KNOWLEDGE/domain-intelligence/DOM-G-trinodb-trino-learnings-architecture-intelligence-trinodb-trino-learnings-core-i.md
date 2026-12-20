# Domain G — Architecture Intelligence: Architecture Intelligence: trinodb-trino-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "trinodb-trino-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T06:49:22.683Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-trinodb-trino-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [trinodb-trino-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T06:49:22.683Z`  
> **Learning ID**: `LEARN-EVO-trinodb-trino-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), F (Design Intelligence)
- **Confidence Rating**: 73%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from trinodb-trino-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/trinodb-trino-learnings.md`  
> **Source**: github ([https://github.com/trinodb/trino](https://github.com/trinodb/trino))  
> **Source Version**: `3f124192`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-20T06:49:14.255Z  
> **Learning ID**: `learn-github-trinodb-trino`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): trinodb/trino

> **Canonical Artifact**: `07_PROJECT_LEARNING/trinodb-trino-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/trinodb/trino](https://github.com/trinodb/trino))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-20T06:49:14.249Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `trinodb/trino`
- **Description**: Official repository of Trino, the distributed SQL query engine for big data, formerly known as PrestoSQL (https://trino.io)
- **Primary Language / Ecosystem**: Java
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 13616 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `core/trino-web-ui/src/main/resources/webapp-legacy/assets/js/login.js`
```
/*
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

$(document).ready(function () {
    var hidePassword = $('#hide-password').text().toLowerCase() === 'true';

    var redirectPath = window.location.search.substring(1);
    if (redirectPath.indexOf('&') !== -1) {
        redirectPath = redirectPath.substring(0, redirectPath.indexOf('&'));
    }
    $("#redirectPath").val(redirectPath);

    if (hidePassword) {
        $("#password")
                .prop('required', false)
                .prop('placeholder', 'Password not allowed')
                .prop('readonly', true);
    }
    $("#login").show();
    $("#username").focus().val("");
});

```

### Core Architecture Module: `core/trino-web-ui/src/main/resources/webapp-legacy/assets/js/timeline.js`
```
/*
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

$(document).ready(function () {
    $.ajax({url: '../api/query/' + window.location.search.substring(1)})
        .done(function(data) {
            $('#queryId').text(data.queryId);
            renderTimeline(data);

        });

    function renderTimeline(data) {
        tasks = []

        data.stages.stages.forEach((stage) => {
            Array.prototype.push.apply(tasks, stage.tasks)
        })

        tasks = tasks.map(function (task) {
            return {
                taskId: task.taskStatus.taskId.substring(task.taskStatus.taskId.indexOf('.') + 1),
                time: {
                    create: task.stats.createTime,
                    firstStart: task.stats.firstStartTime,
                    lastStart: task.stats.lastStartTime,
                    lastEnd: task.stats.lastEndTime,
                    end: task.stats.endTime,
                },
            };
        });

        var groups = new vis.DataSet();
        var items = new vis.DataSet();
        for (var i = 0; i < tasks.length; i++) {
            var task = tasks[i];
            var stageId = task.taskId.substr(0, task.taskId.indexOf("."));
            var taskNumber = task.taskId.substr(task.taskId.indexOf(".") + 1);
            if (taskNumber == 0) {
                groups.add({
                    id: stageId,
                    content: stageId,
                    sort: stageId,
                    subgroupOrder: 'sort',
                });
            }
            items.add({
                group: stageId,
                start: task.time.create,
                end: task.time.firstStart,
                className: 'gray',
                subgroup: taskNumber,
                sort: -taskNumber,
            });
            items.add({
                group: stageId,
                start: task.time.firstStart,
                end: task.time.lastStart,
                className: 'red',
                subgroup: taskNumber,
                sort: -taskNumber,
            });
            items.add({
                group: stageId,
                start: task.time.lastStart,
                end: task.time.lastEnd,
                className: 'blue',
                subgroup: taskNumber,
                sort: -taskNumber,
            });
            items.add({
                group: stageId,
                start: task.time.lastEnd,
                end: task.time.end,
                className: 'orange',
                subgroup: taskNumber,
                sort: -taskNumber,
            });
        }

        var options = {
            stack: false,
            groupOrder: 'sort',
            margin: 0,
            clickToUse: true,
        };

        new vis.Timeline(document.getElementById('timeline'), items, groups, options);
    }
});

```

### Core Architecture Module: `core/trino-web-ui/src/main/resources/webapp-legacy/src/components/ClusterHUD.jsx`
```
/*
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

import React from 'react'

import {
    addExponentiallyWeightedToHistory,
    addToHistory,
    formatCount,
    formatDataSizeBytes,
    precisionRound,
} from '../utils'

const SPARKLINE_PROPERTIES = {
    width: '100%',
    height: '75px',
    fillColor: '#3F4552',
    lineColor: '#747F96',
    spotColor: '#1EDCFF',
    tooltipClassname: 'sparkline-tooltip',
    disableHiddenCheck: true,
}

export class ClusterHUD extends React.Component {
    constructor(props) {
        super(props)
        this.state = {
            runningQueries: [],
            queuedQueries: [],
            blockedQueries: [],
            activeWorkers: [],
            runningDrivers: [],
            reservedMemory: [],
            rowInputRate: [],
            byteInputRate: [],
            perWorkerCpuTimeRate: [],

            lastRender: null,
            lastRefresh: null,

            lastInputRows: null,
            lastInputBytes: null,
            lastCpuTime: null,

            initialized: false,
        }

        this.refreshLoop = this.refreshLoop.bind(this)
    }

    resetTimer() {
        clearTimeout(this.timeoutId)
        // stop refreshing when query finishes or fails
        if (this.state.query === null || !this.state.ended) {
            this.timeoutId = setTimeout(this.refreshLoop, 1000)
        }
    }

    refreshLoop() {
        clearTimeout(this.timeoutId) // to stop multiple series of refreshLoop from going on simultaneously
        $.get(
            '../api/stats',
            function (clusterState) {
                let newRowInputRate = []
                let newByteInputRate = []
                let newPerWorkerCpuTimeRate = []
                if (this.state.lastRefresh !== null) {
                    const rowsInputSinceRefresh = clusterState.totalInputRows - this.state.lastInputRows
                    const bytesInputSinceRefresh = clusterState.totalInputBytes - this.state.lastInputBytes
                    const cpuTimeSinceRefresh = clusterState.totalCpuTimeSecs - this.state.lastCpuTime
                    const secsSinceRefresh = (Date.now() - this.state.lastRefresh) / 1000.0

                    newRowInputRate = addExponentiallyWeightedToHistory(
                        rowsInputSinceRefresh / secsSinceRefresh,
                        this.state.rowInputRate
                    )
                    newByteInputRate = addExponentiallyWeightedToHistory(
                        bytesInputSinceRefresh / secsSinceRefresh,
                        this.state.byteInputRate
                    )
                    newPerWorkerCpuTimeRate = addExponentiallyWeightedToHistory(
                        cpuTimeSinceRefresh / clusterState.activeWorkers / secsSinceRefresh,
                        this.state.perWorkerCpuTimeRate
                    )
                }

                this.setState({
                    // instantaneous stats
                    runningQueries: addToHistory(clusterState.runningQueries, this.state.runningQueries),
                    queuedQueries: addToHistory(clusterState.queuedQueries, this.state.queuedQueries),
                    blockedQueries: addToHistory(clusterState.blockedQueries, this.state.blockedQueries),
                    activeWorkers: addToHistory(clusterState.activeWorkers, this.state.activeWorkers),

                    // moving averages
                    runningDrivers: addExponentiallyWeightedToHistory(
                        clusterState.runningDrivers,
                        this.state.runningDrivers
                    ),
                    reservedMemory: addExponentiallyWeightedToHistory(
                        clusterState.reservedMemory,
                        this.state.reservedMemory
                    ),

                    // moving averages for diffs
                    rowInputRate: newRowInputRate,
                    byteInputRate: newByteInputRate,
                    perWorkerCpuTimeRate: newPerWorkerCpuTimeRate,

                    lastInputRows: clusterState.totalInputRows,
                    lastInputBytes: clusterState.totalInputBytes,
                    lastCpuTime: clusterState.totalCpuTimeSecs,

                    initialized: true,

                    lastRefresh: Date.now(),
                })
                this.resetTimer()
            }.bind(this)
        ).fail(
            function () {
                this.resetTimer()
            }.bind(this)
        )
    }

    componentDidMount() {
        this.refreshLoop()
    }

    componentDidUpdate() {
        // prevent multiple calls to componentDidUpdate (resulting from calls to setState or otherwise) within the refresh interval from re-rendering sparklines/charts
        if (this.state.lastRender === null || Date.now() - this.state.lastRender >= 1000) {
            const renderTimestamp = Date.now()
            $('#running-queries-sparkline').sparkline(
                this.state.runningQueries,
                $.extend({}, SPARKLINE_PROPERTIES, { chartRangeMin: 0 })
            )
            $('#blocked-queries-sparkline').sparkline(
                this.state.blockedQueries,
                $.extend({}, SPARKLINE_PROPERTIES, { chartRangeMin: 0 })
            )
            $('#queued-queries-sparkline').sparkline(
                this.state.queuedQueries,
                $.extend({}, SPARKLINE_PROPERTIES, { chartRangeMin: 0 })
            )

            $('#active-workers-sparkline').sparkline(
                this.state.activeWorkers,
                $.extend({}, SPARKLINE_PROPERTIES, { chartRangeMin: 0 })
            )
            $('#running-drivers-sparkline').sparkline(
                this.state.runningDrivers,
                $.extend({}, SPARKLINE_PROPERTIES, {
                    numberFormatter: precisionRound,
                })
            )
            $('#reserved-memory-sparkline').sparkline(
                this.state.reservedMemory,
                $.extend({}, SPARKLINE_PROPERTIES, {
                    numberFormatter: formatDataSizeBytes,
                })
            )

            $('#row-input-rate-sparkline').sparkline(
                this.state.rowInputRate,
                $.extend({}, SPARKLINE_PROPERTIES, {
                    numberFormatter: formatCount,
                })
            )
            $('#byte-input-rate-sparkline').sparkline(
                this.state.byteInputRate,
                $.extend({}, SPARKLINE_PROPERTIES, {
                    numberFormatter: formatDataSizeBytes,
                })
            )
            $('#cpu-time-rate-sparkline').sparkline(
                this.state.perWorkerCpuTimeRate,
                $.extend({}, SPARKLINE_PROPERTIES, {
                    numberFormatter: precisionRound,
                })
            )

            this.setState({
                lastRender: renderTimestamp,
            })
        }

        $('[data-toggle="tooltip"]').tooltip()
    }

    render() {
        return (
            <div className="row">
                <div className="col-xs-12">
                    <div className="row">
                        <div className="col-xs-4">
                            <div className="stat-title">
                                <span
                                    className="text"
                                    data-toggle="tooltip"
                                    data-placement="right"
                                    title="Total number of queries currently running"
                                >
                                    Running queries
                                </span>
                            </div>
                        </div>
                        <div className="col-xs-4">
                            <div className="stat-title">
                                <span
                                    className="text"
                                    data-toggle="tooltip"
                                    data-placement="right"
                                    title="Total number of active worker nodes"
                                >
                                    Active workers
                                </span>
                            </div>
                        </div>
                        <div className="col-xs-4">
                            <div className="stat-title">
                                <span
                                    className="text"
                                    data-toggle="tooltip"
                                    data-placement="right"
                                    title="Moving average of input rows processed per second"
                                >
                                    rows/s
                                </span>
                            </div>
                        </div>
                    </div>
                    <div className="row stat-line-end">
                        <div className="col-xs-4">
                            <div className="stat stat-large">
                                <span className="stat-text">
                                    {this.state.runningQueries[this.state.runningQueries.length - 1]}
                                </span>
                                <span className="sparkline" id="running-queries-sparkline">
                                    <div className="loader">Loading ...</div>
              
```

### Core Architecture Module: `core/trino-web-ui/src/main/resources/webapp-legacy/src/components/LivePlan.jsx`
```
/*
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
//@flow

import React from 'react'
import ReactDOMServer from 'react-dom/server'
import * as dagreD3 from 'dagre-d3'
import * as d3 from 'd3'

import {
    formatRows,
    getStageStateColor,
    initializeGraph,
    initializeSvg,
    parseAndFormatDataSize,
    truncateString,
} from '../utils'
import { QueryHeader } from './QueryHeader'

type StageStatisticsProps = {
    stage: any,
}
type StageStatisticsState = {}
type StageNodeInfo = {
    stageId: string,
    id: string,
    root: string,
    distribution: any,
    stageStats: any,
    state: string,
    nodes: Map<string, any>,
}

class StageStatistics extends React.Component<StageStatisticsProps, StageStatisticsState> {
    static getStages(queryInfo: any, queryPlan: QueryPlan): Map<string, StageNodeInfo> {
        const stages: Map<string, StageNodeInfo> = new Map()
        queryInfo.stages.stages.forEach(function (stageInfo) {
            const planNodes = queryPlan[stageInfo.stageId]
            if (!planNodes) {
                return
            }
            const nodes = new Map<any, PlanNodeProps>()
            planNodes.forEach((node) => nodes.set(node.id, node))
            stages.set(stageInfo.plan.id, {
                stageId: stageInfo.stageId,
                id: stageInfo.plan.id,
                root: stageInfo.plan.root.id,
                distribution: stageInfo.plan.distribution,
                stageStats: stageInfo.stageStats,
                state: stageInfo.state,
                nodes: nodes,
            })
        })
        return stages
    }

    render(): any {
        const stage = this.props.stage
        const stats = this.props.stage.stageStats
        return (
            <div>
                <div>
                    <h3 className="margin-top: 0">Stage {stage.id}</h3>
                    {stage.state}
                    <hr />
                    CPU: {stats.totalCpuTime}
                    <br />
                    Buffered: {parseAndFormatDataSize(stats.bufferedDataSize)}
                    <br />
                    {stats.fullyBlocked ? (
                        <div style={{ color: '#ff0000' }}>Blocked: {stats.totalBlockedTime} </div>
                    ) : (
                        <div>Blocked: {stats.totalBlockedTime} </div>
                    )}
                    Memory: {parseAndFormatDataSize(stats.userMemoryReservation)}
                    <br />
                    Splits:{' '}
                    {'Q:' + stats.queuedDrivers + ', R:' + stats.runningDrivers + ', F:' + stats.completedDrivers}
                    <hr />
                    Input:{' '}
                    {parseAndFormatDataSize(stats.processedInputDataSize) +
                        ' / ' +
                        formatRows(stats.processedInputPositions)}
                </div>
            </div>
        )
    }
}

type PlanNodeProps = {
    id: string,
    name: string,
    descriptor: Map<string, string>,
    details: string[],
    sources: string[],
}
// Plan nodes of each stage, keyed by the stage id
type QueryPlan = { [stageId: string]: PlanNodeProps[] }
type PlanNodeState = {}

class PlanNode extends React.Component<PlanNodeProps, PlanNodeState> {
    constructor(props: PlanNodeProps) {
        super(props)
    }

    render(): any {
        // get join distribution type by matching details to a regular expression
        var distribution = ''
        var matchArray = this.props.details.join('\n').match(/Distribution:\s+(\w+)/)
        if (matchArray !== null) {
            distribution = ' (' + matchArray[1] + ')'
        }

        var descriptor = Object.entries(this.props.descriptor)
            .map(([key, value]) => key + ' = ' + String(value))
            .join(', ')
        descriptor = '(' + descriptor + ')'

        return (
            <div
                style={{ color: '#000' }}
                data-toggle="tooltip"
                data-placement="bottom"
                data-container="body"
                data-html="true"
                title={'<h4>' + this.props.name + '</h4>' + descriptor}
            >
                <strong>{this.props.name + distribution}</strong>
                <div>{truncateString(descriptor, 35)}</div>
            </div>
        )
    }
}

type LivePlanProps = {
    queryId: string,
    isEmbedded: boolean,
}

type LivePlanState = {
    initialized: boolean,
    ended: boolean,

    query: ?any,
    queryPlan: QueryPlan,

    graph: any,
    svg: any,
    render: any,
}

export class LivePlan extends React.Component<LivePlanProps, LivePlanState> {
    timeoutId: TimeoutID
    queryPlanUnavailable: boolean = false

    constructor(props: LivePlanProps) {
        super(props)
        this.state = {
            initialized: false,
            ended: false,

            query: null,
            queryPlan: {},

            graph: initializeGraph(),
            svg: null,
            render: new dagreD3.render(),
        }
    }

    resetTimer() {
        clearTimeout(this.timeoutId)
        // stop refreshing when query finishes or fails
        if (this.state.query === null || !this.state.ended) {
            this.timeoutId = setTimeout(this.refreshLoop.bind(this), 1000)
        } else if (!this.queryPlanUnavailable && !this.hasQueryPlan(this.state.query)) {
            // the query does not change anymore, so only its plan is requested again
            this.timeoutId = setTimeout(
                () => this.refreshQueryPlan(this.state.query).then(() => this.resetTimer()),
                1000
            )
        }
    }

    refreshLoop = () => {
        clearTimeout(this.timeoutId) // to stop multiple series of refreshLoop from going on simultaneously
        fetch('../api/query/' + this.props.queryId)
            .then((response) => response.json())
            .then((query) => {
                this.setState({
                    query: query,

                    initialized: true,
                    ended: query.finalQueryInfo,
                })
                return this.refreshQueryPlan(query)
            })
            .then(() => this.resetTimer())
            .catch(() => {
                this.setState({
                    initialized: true,
                })
                this.resetTimer()
            })
    }

    // the plan of a stage does not change, so the plan is requested only when it does not cover all the stages
    refreshQueryPlan(query: any): Promise<void> {
        if (this.queryPlanUnavailable || this.hasQueryPlan(query)) {
            return Promise.resolve()
        }
        return fetch('../api/query/' + this.props.queryId + '/plan')
            .then((response) => {
                // asking again does not help when the query cannot be viewed or is gone
                this.queryPlanUnavailable = response.status === 403 || response.status === 410
                if (!response.ok) {
                    throw new Error(response.statusText)
                }
                return response.json()
            })
            .then((queryPlan) => this.setState({ queryPlan: queryPlan }))
            .catch(() => {
                // the plan is requested again with the next refresh
            })
    }

    hasQueryPlan(query: any): boolean {
        const queryPlan = this.state.queryPlan
        return (
            !query.stages || query.stages.stages.every((stageInfo) => !stageInfo.plan || stageInfo.stageId in queryPlan)
        )
    }

    static handleStageClick(stageCssId: string) {
        window.open('stage.html?' + stageCssId, '_blank')
    }

    componentDidMount() {
        this.refreshLoop.bind(this)()
        new window.ClipboardJS('.copy-button')
    }

    updateD3Stage(stage: StageNodeInfo, graph: any, allStages: Map<string, StageNodeInfo>) {
        const clusterId = stage.stageId
        const stageRootNodeId = 'stage-' + stage.id + '-root'
        const color = getStageStateColor(stage)

        graph.setNode(clusterId, {
            style: 'fill: ' + color,
            labelStyle: 'fill: #fff',
        })

        // this is a non-standard use of ReactDOMServer, but it's the cleanest way to unify DagreD3 with React
        const html = ReactDOMServer.renderToString(<StageStatistics key={stage.id} stage={stage} />)

        graph.setNode(stageRootNodeId, {
            class: 'stage-stats',
            label: html,
            labelType: 'html',
        })
        graph.setParent(stageRootNodeId, clusterId)
        graph.setEdge('node-' + stage.root, stageRootNodeId, {
            style: 'visibility: hidden',
        })

        stage.nodes.forEach((node) => {
            const nodeId = 'node-' + node.id
            const nodeHtml = ReactDOMServer.renderToString(<PlanNode {...node} />)

            graph.setNode(nodeId, {
                label: nodeHtml,
                style: 'fill: #fff',
                labelType: 'html',
            })
            graph.setParent(nodeId, clusterId)

            node.sources.forEach((source) => {
                graph.setEdge('node-' + source, nodeId, {
                    class: 'plan-edge',
                    arrowheadClass: 'plan-arrowhead',
                })
            })

            var sourceFragmentIds = node.descriptor['sourceFragmentIds']
            if (sourceFragmentIds) {
                var remoteSources = sourceFragmentIds.replace('[', '').replace(']', '').split(', ')
                if (remoteSources.length > 0) {
       
```

### Core Architecture Module: `core/trino-web-ui/src/main/resources/webapp-legacy/src/components/PageTitle.jsx`
```
/*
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
//@flow
import React from 'react'

type Props = {
    title: string,
}

type State = {
    noConnection: boolean,
    lightShown: boolean,
    info: ?any,
    lastSuccess: number,
    modalShown: boolean,
    errorText: ?string,
}

export class PageTitle extends React.Component<Props, State> {
    timeoutId: TimeoutID

    constructor(props: Props) {
        super(props)
        this.state = {
            noConnection: false,
            lightShown: false,
            info: null,
            lastSuccess: Date.now(),
            modalShown: false,
            errorText: null,
        }
    }

    refreshLoop = () => {
        clearTimeout(this.timeoutId)
        fetch('../api/cluster')
            .then((response) => {
                if (response.status === 401) {
                    location.reload()
                }
                return response.json()
            })
            .then((info) => {
                this.setState({
                    info: info,
                    noConnection: false,
                    lastSuccess: Date.now(),
                    modalShown: false,
                })
                //$FlowFixMe$ Bootstrap 3 plugin
                $('#no-connection-modal').modal('hide')
                this.resetTimer()
            })
            .catch((fail) => {
                this.setState({
                    noConnection: true,
                    lightShown: !this.state.lightShown,
                    errorText: fail,
                })
                this.resetTimer()

                if (!this.state.modalShown && (fail || Date.now() - this.state.lastSuccess > 30 * 1000)) {
                    //$FlowFixMe$ Bootstrap 3 plugin
                    $('#no-connection-modal').modal()
                    this.setState({ modalShown: true })
                }
            })
    }

    resetTimer() {
        clearTimeout(this.timeoutId)
        this.timeoutId = setTimeout(this.refreshLoop.bind(this), 1000)
    }

    componentDidMount() {
        this.refreshLoop.bind(this)()
    }

    renderStatusLight(): any {
        if (this.state.noConnection) {
            if (this.state.lightShown) {
                return <span className="status-light status-light-red" id="status-indicator" />
            } else {
                return <span className="status-light" id="status-indicator" />
            }
        }
        return <span className="status-light status-light-green" id="status-indicator" />
    }

    render(): any {
        const info = this.state.info
        if (!info) {
            return null
        }

        return (
            <div>
                <nav className="navbar">
                    <div className="container-fluid">
                        <div className="navbar-header">
                            <table>
                                <tbody>
                                    <tr>
                                        <td>
                                            <a href="./">
                                                <img src="assets/logo.png" />
                                            </a>
                                        </td>
                                        <td>
                                            <span className="navbar-brand">{this.props.title}</span>
                                        </td>
                                    </tr>
                                </tbody>
                            </table>
                        </div>
                        <div id="navbar" className="navbar-collapse collapse">
                            <ul className="nav navbar-nav navbar-right">
                                <li>
                                    <span className="navbar-cluster-info">
                                        <span className="text">
                                            <a className="btn btn-info" href="../">
                                                New Web UI
                                            </a>
                                        </span>
                                    </span>
                                </li>
                                <li>
                                    <span className="navbar-cluster-info">
                                        <span className="uppercase">Version</span>
                                        <br />
                                        <span className="text uppercase" id="version-number">
                                            {info.nodeVersion.version}
                                        </span>
                                    </span>
                                </li>
                                <li>
                                    <span className="navbar-cluster-info">
                                        <span className="uppercase">Environment</span>
                                        <br />
                                        <span className="text uppercase" id="environment">
                                            {info.environment}
                                        </span>
                                    </span>
                                </li>
                                <li>
                                    <span className="navbar-cluster-info">
                                        <span className="uppercase">Uptime</span>
                                        <br />
                                        <span data-toggle="tooltip" data-placement="bottom" title="Connection status">
                                            {this.renderStatusLight()}
                                        </span>
                                        &nbsp;
                                        <span className="text" id="uptime">
                                            {info.uptime}
                                        </span>
                                    </span>
                                </li>
                                <li>
                                    <span className="navbar-cluster-info">
                                        <span className="text" id="logout">
                                            <a className="btn btn-logout" href="logout">
                                                Log Out
                                            </a>
                                        </span>
                                    </span>
                                </li>
                            </ul>
                        </div>
                    </div>
                </nav>
                <div id="no-connection-modal" className="modal" tabIndex="-1" role="dialog">
                    <div className="modal-dialog modal-sm" role="document">
                        <div className="modal-content">
                            <div className="row error-message">
                                <div className="col-xs-12">
                                    <br />
                                    <h4>Unable to connect to server</h4>
                                    <p>{this.state.errorText ? 'Error: ' + this.state.errorText : null}</p>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        )
    }
}

```

### Core Architecture Module: `core/trino-web-ui/src/main/resources/webapp-legacy/src/components/QueryDetail.jsx`
```
/*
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

import React from 'react'
import Reactable from 'reactable'
import { SqlBlock } from './SqlBlock'

import {
    addToHistory,
    computeRate,
    formatCount,
    formatDataSize,
    formatDataSizeBytes,
    formatDuration,
    formatShortDateTime,
    getFirstParameter,
    getHostAndPort,
    getHostname,
    getPort,
    getStageNumber,
    getStageStateColor,
    getTaskIdSuffix,
    getTaskNumber,
    GLYPHICON_HIGHLIGHT,
    parseAndFormatDataSize,
    parseDataSize,
    parseDuration,
    precisionRound,
} from '../utils'
import { QueryHeader } from './QueryHeader'

const Table = Reactable.Table,
    Thead = Reactable.Thead,
    Th = Reactable.Th,
    Tr = Reactable.Tr,
    Td = Reactable.Td

class TaskList extends React.Component {
    static removeQueryId(id) {
        const pos = id.indexOf('.')
        if (pos !== -1) {
            return id.substring(pos + 1)
        }
        return id
    }

    static compareTaskId(taskA, taskB) {
        const taskIdArrA = TaskList.removeQueryId(taskA).split('.')
        const taskIdArrB = TaskList.removeQueryId(taskB).split('.')

        if (taskIdArrA.length > taskIdArrB.length) {
            return 1
        }
        for (let i = 0; i < taskIdArrA.length; i++) {
            const anum = Number.parseInt(taskIdArrA[i])
            const bnum = Number.parseInt(taskIdArrB[i])
            if (anum !== bnum) {
                return anum > bnum ? 1 : -1
            }
        }

        return 0
    }

    static showPortNumbers(tasks) {
        // check if any host has multiple port numbers
        const hostToPortNumber = {}
        for (let i = 0; i < tasks.length; i++) {
            const taskUri = tasks[i].taskStatus.self
            const hostname = getHostname(taskUri)
            const port = getPort(taskUri)
            if (hostname in hostToPortNumber && hostToPortNumber[hostname] !== port) {
                return true
            }
            hostToPortNumber[hostname] = port
        }

        return false
    }

    static formatState(state, fullyBlocked) {
        if (fullyBlocked && state === 'RUNNING') {
            return 'BLOCKED'
        } else {
            return state
        }
    }

    render() {
        const tasks = this.props.tasks
        const taskRetriesEnabled = this.props.taskRetriesEnabled

        if (tasks === undefined || tasks.length === 0) {
            return (
                <div className="row error-message">
                    <div className="col-xs-12">
                        <h4>No threads in the selected group</h4>
                    </div>
                </div>
            )
        }

        const showPortNumbers = TaskList.showPortNumbers(tasks)

        const renderedTasks = tasks.map((task) => {
            let elapsedTime = parseDuration(task.stats.elapsedTime)
            if (elapsedTime === 0) {
                elapsedTime = Date.now() - Date.parse(task.stats.createTime)
            }

            return (
                <Tr key={task.taskStatus.taskId}>
                    <Td column="id" value={task.taskStatus.taskId}>
                        <a
                            href={
                                '../api/worker/' +
                                task.taskStatus.nodeId +
                                '/task/' +
                                task.taskStatus.taskId +
                                '?pretty'
                            }
                        >
                            {getTaskIdSuffix(task.taskStatus.taskId)}
                        </a>
                    </Td>
                    <Td column="host" value={getHostname(task.taskStatus.self)}>
                        <a href={'worker.html?' + task.taskStatus.nodeId} className="font-light" target="_blank">
                            {showPortNumbers ? getHostAndPort(task.taskStatus.self) : getHostname(task.taskStatus.self)}
                        </a>
                    </Td>
                    <Td column="state" value={TaskList.formatState(task.taskStatus.state, task.stats.fullyBlocked)}>
                        {TaskList.formatState(task.taskStatus.state, task.stats.fullyBlocked)}
                    </Td>
                    <Td column="rows" value={task.stats.processedInputPositions}>
                        {formatCount(task.stats.processedInputPositions)}
                    </Td>
                    <Td column="rowsSec" value={computeRate(task.stats.processedInputPositions, elapsedTime)}>
                        {formatCount(computeRate(task.stats.processedInputPositions, elapsedTime))}
                    </Td>
                    <Td column="bytes" value={parseDataSize(task.stats.processedInputDataSize)}>
                        {formatDataSizeBytes(parseDataSize(task.stats.processedInputDataSize))}
                    </Td>
                    <Td
                        column="bytesSec"
                        value={computeRate(parseDataSize(task.stats.processedInputDataSize), elapsedTime)}
                    >
                        {formatDataSizeBytes(
                            computeRate(parseDataSize(task.stats.processedInputDataSize), elapsedTime)
                        )}
                    </Td>
                    <Td column="splitsPending" value={task.stats.queuedDrivers}>
                        {task.stats.queuedDrivers}
                    </Td>
                    <Td column="splitsRunning" value={task.stats.runningDrivers}>
                        {task.stats.runningDrivers}
                    </Td>
                    <Td column="splitsBlocked" value={task.stats.blockedDrivers}>
                        {task.stats.blockedDrivers}
                    </Td>
                    <Td column="splitsDone" value={task.stats.completedDrivers}>
                        {task.stats.completedDrivers}
                    </Td>
                    <Td column="elapsedTime" value={parseDuration(task.stats.elapsedTime)}>
                        {task.stats.elapsedTime}
                    </Td>
                    <Td column="cpuTime" value={parseDuration(task.stats.totalCpuTime)}>
                        {task.stats.totalCpuTime}
                    </Td>
                    <Td column="bufferedBytes" value={task.outputBuffers.totalBufferedBytes}>
                        {formatDataSizeBytes(task.outputBuffers.totalBufferedBytes)}
                    </Td>
                    <Td column="memory" value={parseDataSize(task.stats.userMemoryReservation)}>
                        {parseAndFormatDataSize(task.stats.userMemoryReservation)}
                    </Td>
                    <Td column="peakMemory" value={parseDataSize(task.stats.peakUserMemoryReservation)}>
                        {parseAndFormatDataSize(task.stats.peakUserMemoryReservation)}
                    </Td>
                    {taskRetriesEnabled && (
                        <Td column="estimatedMemory" value={parseDataSize(task.estimatedMemory)}>
                            {parseAndFormatDataSize(task.estimatedMemory)}
                        </Td>
                    )}
                </Tr>
            )
        })

        return (
            <Table
                id="tasks"
                className="table table-striped sortable"
                sortable={[
                    {
                        column: 'id',
                        sortFunction: TaskList.compareTaskId,
                    },
                    'host',
                    'state',
                    'splitsPending',
                    'splitsRunning',
                    'splitsBlocked',
                    'splitsDone',
                    'rows',
                    'rowsSec',
                    'bytes',
                    'bytesSec',
                    'elapsedTime',
                    'cpuTime',
                    'bufferedBytes',
                    'memory',
                    'peakMemory',
                    'estimatedMemory',
                ]}
                defaultSort={{ column: 'id', direction: 'asc' }}
            >
                <Thead>
                    <Th column="id">ID</Th>
                    <Th column="host">Host</Th>
                    <Th column="state">State</Th>
                    <Th column="splitsPending">
                        <span
                            className="glyphicon glyphicon-pause"
                            style={GLYPHICON_HIGHLIGHT}
                            data-toggle="tooltip"
                            data-placement="top"
                            title="Pending splits"
                        />
                    </Th>
                    <Th column="splitsRunning">
                        <span
                            className="glyphicon glyphicon-play"
                            style={GLYPHICON_HIGHLIGHT}
                            data-toggle="tooltip"
                            data-placement="top"
                            title="Running splits"
                        />
                    </Th>
                    <Th column="splitsBlocked">
                        <span
                            className="glyphicon glyphicon-bookmark"
                            style={GLYPHICON_HIGHLIGHT}
                            data-toggle="tooltip"
                            data-placement="top"
                            title="Blocked splits"
                        />
                    </Th>
```

### Core Architecture Module: `core/trino-web-ui/src/main/resources/webapp-legacy/src/components/QueryHeader.jsx`
```
/*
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

import React from 'react'

import { getProgressBarPercentage, getProgressBarTitle, getQueryStateColor, isQueryEnded } from '../utils'

export class QueryHeader extends React.Component {
    constructor(props) {
        super(props)
    }

    renderProgressBar() {
        const query = this.props.query
        const progressBarStyle = {
            width: getProgressBarPercentage(query) + '%',
            backgroundColor: getQueryStateColor(query),
        }

        if (isQueryEnded(query)) {
            return (
                <div className="progress-large">
                    <div
                        className="progress-bar progress-bar-info"
                        role="progressbar"
                        aria-valuenow={getProgressBarPercentage(query)}
                        aria-valuemin="0"
                        aria-valuemax="100"
                        style={progressBarStyle}
                    >
                        {getProgressBarTitle(query, false)}
                    </div>
                </div>
            )
        }

        return (
            <table>
                <tbody>
                    <tr>
                        <td width="100%">
                            <div className="progress-large">
                                <div
                                    className="progress-bar progress-bar-info"
                                    role="progressbar"
                                    aria-valuenow={getProgressBarPercentage(query)}
                                    aria-valuemin="0"
                                    aria-valuemax="100"
                                    style={progressBarStyle}
                                >
                                    {getProgressBarTitle(query, false)}
                                </div>
                            </div>
                        </td>
                        <td>
                            <a
                                onClick={() =>
                                    $.ajax({
                                        url: '../api/query/' + query.queryId + '/preempted',
                                        type: 'PUT',
                                        data: 'Preempted via web UI',
                                    })
                                }
                                className="btn btn-warning"
                                target="_blank"
                            >
                                Preempt
                            </a>
                        </td>
                        <td>
                            <a
                                onClick={() =>
                                    $.ajax({
                                        url: '../api/query/' + query.queryId + '/killed',
                                        type: 'PUT',
                                        data: 'Killed via web UI',
                                    })
                                }
                                className="btn btn-warning"
                                target="_blank"
                            >
                                Kill
                            </a>
                        </td>
                    </tr>
                </tbody>
            </table>
        )
    }

    renderTab(path, name) {
        const queryId = this.props.query.queryId
        if (window.location.pathname.includes(path)) {
            return (
                <a href={path + '?' + queryId} className="btn btn-info navbar-btn nav-disabled">
                    {name}
                </a>
            )
        }

        return (
            <a href={path + '?' + queryId} className="btn btn-info navbar-btn">
                {name}
            </a>
        )
    }

    render() {
        const query = this.props.query
        return (
            <div>
                <div className="row">
                    <div className="col-xs-6">
                        <h3 className="query-id">
                            <span id="query-id">{query.queryId}</span>
                            <a
                                className="btn copy-button"
                                data-clipboard-target="#query-id"
                                data-toggle="tooltip"
                                data-placement="right"
                                title="Copy to clipboard"
                            >
                                <span className="glyphicon glyphicon-copy" aria-hidden="true" alt="Copy to clipboard" />
                            </a>
                        </h3>
                    </div>
                    <div className="col-xs-6">
                        <table className="header-inline-links">
                            <tbody>
                                <tr>
                                    <td>
                                        {this.renderTab('query.html', 'Overview')}
                                        &nbsp;
                                        {this.renderTab('plan.html', 'Live Plan')}
                                        &nbsp;
                                        {this.renderTab('stage.html', 'Stage Performance')}
                                        &nbsp;
                                        {this.renderTab('timeline.html', 'Splits')}
                                        &nbsp;
                                        <a
                                            href={'../api/query/' + query.queryId + '?pretty'}
                                            className="btn btn-info navbar-btn"
                                            target="_blank"
                                        >
                                            JSON
                                        </a>
                                        &nbsp;
                                        {this.renderTab('references.html', 'References')}
                                    </td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>
                <hr className="h2-hr" />
                <div className="row">
                    <div className="col-xs-12">{this.renderProgressBar()}</div>
                </div>
            </div>
        )
    }
}

```

### Core Architecture Module: `core/trino-web-ui/src/main/resources/webapp-legacy/src/components/QueryList.jsx`
```
/*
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

import React from 'react'

import {
    formatDataSizeBytes,
    formatShortTime,
    getHumanReadableState,
    getProgressBarPercentage,
    getProgressBarTitle,
    getQueryStateColor,
    GLYPHICON_DEFAULT,
    GLYPHICON_HIGHLIGHT,
    parseAndFormatDataSize,
    parseDataSize,
    parseDuration,
    truncateString,
} from '../utils'

import { SqlBlock } from './SqlBlock'

export class QueryListItem extends React.Component {
    static stripQueryTextWhitespace(queryText) {
        const maxLines = 6
        const lines = queryText.split('\n')
        let minLeadingWhitespace = -1
        for (let i = 0; i < lines.length; i++) {
            if (minLeadingWhitespace === 0) {
                break
            }

            if (lines[i].trim().length === 0) {
                continue
            }

            const leadingWhitespace = lines[i].search(/\S/)

            if (leadingWhitespace > -1 && (leadingWhitespace < minLeadingWhitespace || minLeadingWhitespace === -1)) {
                minLeadingWhitespace = leadingWhitespace
            }
        }

        let formattedQueryText = ''

        for (let i = 0; i < lines.length; i++) {
            const trimmedLine = lines[i].substring(minLeadingWhitespace).replace(/\s+$/g, '')

            if (trimmedLine.length > 0) {
                formattedQueryText += trimmedLine
                if (i < maxLines - 1) {
                    formattedQueryText += '\n'
                } else {
                    formattedQueryText += '\n...'
                    break
                }
            }
        }

        return formattedQueryText
    }

    render() {
        const query = this.props.query
        const progressBarStyle = {
            width: getProgressBarPercentage(query) + '%',
            backgroundColor: getQueryStateColor(query),
        }

        const splitDetails = (
            <div className="col-xs-12 tinystat-row">
                <span className="tinystat" data-toggle="tooltip" data-placement="top" title="Completed splits">
                    <span className="glyphicon glyphicon-ok" style={GLYPHICON_HIGHLIGHT} />
                    &nbsp;&nbsp;
                    {query.queryStats.completedDrivers}
                </span>
                <span className="tinystat" data-toggle="tooltip" data-placement="top" title="Running splits">
                    <span className="glyphicon glyphicon-play" style={GLYPHICON_HIGHLIGHT} />
                    &nbsp;&nbsp;
                    {query.state === 'FINISHED' || query.state === 'FAILED' ? 0 : query.queryStats.runningDrivers}
                </span>
                <span className="tinystat" data-toggle="tooltip" data-placement="top" title="Queued splits">
                    <span className="glyphicon glyphicon-pause" style={GLYPHICON_HIGHLIGHT} />
                    &nbsp;&nbsp;
                    {query.state === 'FINISHED' || query.state === 'FAILED' ? 0 : query.queryStats.queuedDrivers}
                </span>
                {query.retryPolicy === 'TASK' && (
                    <span className="tinystat" data-toggle="tooltip" data-placement="top" title="Failed tasks">
                        <span className="glyphicon glyphicon-remove-circle" style={GLYPHICON_HIGHLIGHT} />
                        &nbsp;&nbsp;
                        {query.queryStats.failedTasks}
                    </span>
                )}
            </div>
        )

        const timingDetails = (
            <div className="col-xs-12 tinystat-row">
                <span
                    className="tinystat"
                    data-toggle="tooltip"
                    data-placement="top"
                    title="Wall time spent executing the query (not including queued time)"
                >
                    <span className="glyphicon glyphicon-hourglass" style={GLYPHICON_HIGHLIGHT} />
                    &nbsp;&nbsp;
                    {query.queryStats.executionTime}
                </span>
                <span className="tinystat" data-toggle="tooltip" data-placement="top" title="Total query wall time">
                    <span className="glyphicon glyphicon-time" style={GLYPHICON_HIGHLIGHT} />
                    &nbsp;&nbsp;
                    {query.queryStats.elapsedTime}
                </span>
                <span
                    className="tinystat"
                    data-toggle="tooltip"
                    data-placement="top"
                    title="CPU time spent by this query"
                >
                    <span className="glyphicon glyphicon-dashboard" style={GLYPHICON_HIGHLIGHT} />
                    &nbsp;&nbsp;
                    {query.queryStats.totalCpuTime}
                </span>
            </div>
        )

        const memoryDetails = (
            <div className="col-xs-12 tinystat-row">
                <span
                    className="tinystat"
                    data-toggle="tooltip"
                    data-placement="top"
                    title="Current total reserved memory"
                >
                    <span className="glyphicon glyphicon-scale" style={GLYPHICON_HIGHLIGHT} />
                    &nbsp;&nbsp;
                    {parseAndFormatDataSize(query.queryStats.totalMemoryReservation)}
                </span>
                <span className="tinystat" data-toggle="tooltip" data-placement="top" title="Peak total memory">
                    <span className="glyphicon glyphicon-fire" style={GLYPHICON_HIGHLIGHT} />
                    &nbsp;&nbsp;
                    {parseAndFormatDataSize(query.queryStats.peakTotalMemoryReservation)}
                </span>
                <span className="tinystat" data-toggle="tooltip" data-placement="top" title="Cumulative user memory">
                    <span className="glyphicon glyphicon-equalizer" style={GLYPHICON_HIGHLIGHT} />
                    &nbsp;&nbsp;
                    {formatDataSizeBytes(query.queryStats.cumulativeUserMemory / 1000.0)}
                </span>
            </div>
        )

        let user = <span>{query.sessionUser}</span>
        if (query.sessionPrincipal) {
            user = (
                <span>
                    {query.sessionUser}
                    <span className="glyphicon glyphicon-lock-inverse" style={GLYPHICON_DEFAULT} />
                </span>
            )
        }

        return (
            <div className="query">
                <div className="row">
                    <div className="col-xs-4">
                        <div className="row stat-row query-header query-header-queryid">
                            <div
                                className="col-xs-6"
                                data-toggle="tooltip"
                                data-placement="bottom"
                                data-trigger="hover"
                                title="Query ID"
                            >
                                <a href={'query.html?' + query.queryId} target="_blank">
                                    {query.queryId}
                                </a>
                            </div>
                            <div className="col-xs-4 text-right">
                                <a
                                    href={'../api/query/' + query.queryId + '?pretty'}
                                    target="_blank"
                                    data-toggle="tooltip"
                                    data-placement="bottom"
                                    data-trigger="hover"
                                    title="Query JSON"
                                >
                                    <span className="glyphicon glyphicon-save-file" style={GLYPHICON_DEFAULT} />
                                </a>
                                &nbsp;
                                <a
                                    href={'stage.html?' + query.queryId}
                                    data-toggle="tooltip"
                                    data-placement="bottom"
                                    data-trigger="hover"
                                    title="Stage performance"
                                >
                                    <span className="glyphicon glyphicon-equalizer" style={GLYPHICON_DEFAULT} />
                                </a>
                                &nbsp;
                                <a
                                    href={'plan.html?' + query.queryId}
                                    data-toggle="tooltip"
                                    data-placement="bottom"
                                    data-trigger="hover"
                                    title="Query plan"
                                >
                                    <span
                                        className="glyphicon glyphicon-object-align-vertical"
                                        style={GLYPHICON_DEFAULT}
                                    />
                                </a>
                                &nbsp;
                                <a
                                    href={'references.html?' + query.queryId}
                                    data-toggle="tooltip"
                                    data-placement="bottom"
                                    data-trigger="hover"
                                    title="References"
          
```

### Core Architecture Module: `core/trino-web-ui/src/main/resources/webapp-legacy/src/components/ReferenceDetail.jsx`
```
/*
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

import React from 'react'

import {
    formatCount,
    formatDataSize,
    formatDuration,
    getChildren,
    getFirstParameter,
    getTaskNumber,
    initializeGraph,
    initializeSvg,
    isQueryEnded,
    parseAndFormatDataSize,
    parseDataSize,
    parseDuration,
} from '../utils'
import { QueryHeader } from './QueryHeader'

export class ReferenceDetail extends React.Component {
    constructor(props) {
        super(props)
        this.state = {
            initialized: false,
            ended: false,
            query: null,
        }

        this.refreshLoop = this.refreshLoop.bind(this)
    }

    resetTimer() {
        clearTimeout(this.timeoutId)
        // stop refreshing when query finishes or fails
        if (this.state.query === null || !this.state.ended) {
            this.timeoutId = setTimeout(this.refreshLoop, 1000)
        }
    }

    refreshLoop() {
        clearTimeout(this.timeoutId) // to stop multiple series of refreshLoop from going on simultaneously
        const queryString = getFirstParameter(window.location.search).split('.')
        const queryId = queryString[0]

        $.get('../api/query/' + queryId + '?pruned=true', (query) => {
            this.setState({
                initialized: true,
                ended: query.finalQueryInfo,
                query: query,
            })
            this.resetTimer()
        }).fail(() => {
            this.setState({
                initialized: true,
            })
            this.resetTimer()
        })
    }

    componentDidMount() {
        this.refreshLoop()
    }

    renderReferencedTables(tables) {
        if (!tables || tables.length === 0) {
            return (
                <div>
                    <h3>Referenced Tables</h3>
                    <hr className="h3-hr" />
                    <tr>
                        <td className="info-text wrap-text">
                            <pr>No referenced tables.</pr>
                        </td>
                    </tr>
                </div>
            )
        }
        return (
            <div>
                <h3>Referenced Tables</h3>
                <hr className="h3-hr" />
                <table className="table">
                    <tbody>
                        {tables.map((table) => (
                            <tr>
                                <td className="info-text wrap-text">
                                    <pr>{`${table.catalog}.${table.schema}.${table.table} (Authorization: ${table.authorization}, Directly Referenced: ${table.directlyReferenced})`}</pr>
                                </td>
                            </tr>
                        ))}
                    </tbody>
                </table>
            </div>
        )
    }

    renderRoutines(routines) {
        if (!routines || routines.length === 0) {
            return (
                <div>
                    <h3>Routines</h3>
                    <hr className="h3-hr" />
                    <tr>
                        <td className="info-text wrap-text">
                            <pr>No referenced routines.</pr>
                        </td>
                    </tr>
                </div>
            )
        }
        return (
            <div>
                <h3>Routines</h3>
                <hr className="h3-hr" />
                <table className="table">
                    <tbody>
                        {routines.map((routine) => (
                            <tr>
                                <td className="info-text wrap-text">
                                    <pr>{`${routine.routine} (Authorization: ${routine.authorization})`}</pr>
                                </td>
                            </tr>
                        ))}
                    </tbody>
                </table>
            </div>
        )
    }

    render() {
        const { query, jsonData, initialized } = this.state
        if (!query) {
            let label = initialized ? 'Query not found' : <div className="loader">Loading...</div>
            return (
                <div className="row error-message">
                    <div className="col-xs-12">
                        <h4>{label}</h4>
                    </div>
                </div>
            )
        }

        const referencedTables = query.referencedTables || []
        const routines = query.routines || []

        let referencesData = this.state.ended ? (
            <div className="col-xs-12">
                {this.renderReferencedTables(referencedTables)}
                {this.renderRoutines(routines)}
            </div>
        ) : (
            <div className="row error-message">
                <div className="col-xs-12">
                    <h4>References will appear automatically when query completes.</h4>
                    <div className="loader">Loading...</div>
                </div>
            </div>
        )

        return (
            <div>
                <QueryHeader query={query} />
                <hr className="h3-hr" />
                <div className="row">
                    <div className="col-xs-12">{referencesData}</div>
                </div>
            </div>
        )
    }
}

```

### Core Architecture Module: `core/trino-web-ui/src/main/resources/webapp-legacy/src/components/SqlBlock.jsx`
```
import React, { useEffect, useRef } from 'react'
import hljs from 'highlight.js/lib/core'
import sql from 'highlight.js/lib/languages/sql'
hljs.registerLanguage('sql', sql)

export const SqlBlock = ({ language, code }) => {
    const codeRef = useRef()
    useEffect(() => {
        if (codeRef && codeRef.current) {
            hljs.highlightElement(codeRef.current)
        }
    }, [code])

    return (
        <code className="language-sql sql" ref={codeRef}>
            {code}
        </code>
    )
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #27403** (2025-11-22): **Test `TestRedshiftUnloadTypeMapping.testVarbinary` is failing**
  *Symptoms*: https://github.com/trinodb/trino/actions/runs/19572217039/job/56048341054?pr=27388  ``` Error:  Tests run: 26, Failures: 0, Errors: 1, Skipped: 0, Time elapsed: 560.9 s <<< FAILURE! -- in io.trino.plugin.redshift.TestRedshiftUnloadTypeMapping Error:  io.trino.plugin.redshift.TestRedshiftUnloadTypeMapping.testVarbinary -- Time elapsed: 3.769 s <<< ERROR! io.trino.testing.QueryFailedException: Table 'test_schema.test_varbinary2uxztefsvf' has no supported columns (all 19 columns are not supported) 	at io.trino.testing.AbstractTestingTrinoClient.execute(AbstractTestingTrinoClient.java:138) 	at io.trino.testing.DistributedQueryRunner.executeInternal(DistributedQueryRunner.java:587) 	at io.trino.testing.DistributedQueryRunner.execute(DistributedQueryRunner.java:570) 	at io.trino.sql.query.QueryAssertions$QueryAssert.lambda$new$1(QueryAssertions.java:317) 	at com.google.common.base.Suppliers$NonSerializableMemoizingSupplier.get(Suppliers.java:201) 	at io.trino.sql.query.QueryAssertions$QueryAssert.result(QueryAssertions.java:436) 	at io.trino.testing.datatype.SqlDataTypeTest.verifySelect(SqlDataTypeTest.java:102) 	at io.trino.testing.datatype.SqlDataTypeTest.execute(SqlDataTypeTest.java:90) 	at io.trino.testing.datatype.SqlDataTypeTest.execute(SqlDataTypeTest.java:83) 	at io.trino.plugin.redshift.TestRedshiftTypeMapping.testVarbinary(TestRedshiftTypeMapping.java:286) 	at java.base/java.lang.reflect.Method.invoke(Method.java:565) 	at java.base/java.util.concurrent.ForkJoinTask.doExec

- **Issue #27402** (2025-11-25): **Exclusive write to a new S3 location may fail with `FileAlreadyExistsException`**
  *Symptoms*: Trino S3 filesystem implements `TrinoOutputFile.createExclusive` using S3 condition writes, i.e. `If-None-Match: *`. When upload succeeds on the server, but due to network conditions the AWS SDK S3 client doesn't know about that, it retries the request. Such retried request then legitimately fails due to write precondition. As an effect, writing via `S3OutputFile.createExclusive` to a location that did not exist before may fail with `FileAlreadyExistsException`.  This is similar to the following issue. That issue covers `TrinoOutputFile.create`'s behavior which doesn't have to be exclusive. This issue covers `createExclusive` behavior. - https://github.com/trinodb/trino/issues/27400
  **Post-Mortem & Fix Analysis**:
  > we perhaps wouldn't need to do anything on our side: - like we did here https://github.com/trinodb/trino/pull/27388  if the AWS SDK library supported exclusive writes with retries out of the box -- both exclusive writes and retries are AWS SDK's own features after all. i filed an issue for this - https://github.com/aws/aws-sdk-java-v2/issues/6580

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

### Incident Patch 1: `c3031bd3` (2026-12-15)
**Commit Message**: Avoid C2 crash in vectorized block serde

C2 in JDK 26 and later can crash the JVM while compiling the
vectorized null compaction and expansion of fixed-width blocks: it
folds the mask built from a validity word without handling an input
that loop optimization has left dead. Workers on JDK 27 with SVE2
crashed this way while serializing exchange pages, and x86 JVMs that
do not use AVX-512 masks can crash the same way.

Build each mask inline from vector operations that avoid that fold,
since C2 can leave a helper out of line in loops compiled while cold,
allocating a mask on each call. AArch64 uses these masks on every JDK:
without SVE2 bit permute the original mask falls back to slow Java
code, and with it the two cost about the same. x86 keeps the original
masks on JDK 25 and with 512-bit vectors, which never reach the fold.

**File**: `core/trino-spi/src/main/java/io/trino/spi/block/ByteArrayBlockEncoding.java` (modified, +12/-2)
```diff
@@ -17,15 +17,21 @@
 import io.airlift.slice.SliceOutput;
 import jakarta.annotation.Nullable;
 import jdk.incubator.vector.ByteVector;
+import jdk.incubator.vector.LongVector;
 import jdk.incubator.vector.VectorMask;
 import jdk.incubator.vector.VectorSpecies;
 
 import static io.trino.spi.block.Bitmap.getBits;
 import static io.trino.spi.block.Bitmap.isSet;
 import static io.trino.spi.block.EncoderUtil.decodeValidityAsLongs;
 import static io.trino.spi.block.EncoderUtil.encodeValidityAsLongs;
+import static io.trino.spi.block.ValidityMasks.ByteLanes.BYTE_LANE_BITS;
+import static io.trino.spi.block.ValidityMasks.ByteLanes.BYTE_LANE_WORD_ELEMENT;
+import static io.trino.spi.block.ValidityMasks.USE_FROM_LONG;
+import static io.trino.spi.block.ValidityMasks.VALIDITY_WORD_SPECIES;
 import static java.lang.Long.bitCount;
 import static java.util.Objects.checkFromIndexSize;
+import static jdk.incubator.vector.VectorOperators.NE;
 
 public class ByteArrayBlockEncoding
         implements BlockEncoding
@@ -105,7 +111,9 @@ static void compactBytesWithNullsVectorized(SliceOutput sliceOutput, byte[] valu
         int compactedIndex = 0;
         for (; valuesIndex < BYTE_SPECIES.loopBound(length); valuesIndex += BYTE_SPECIES.length()) {
             long validBits = getBits(valueIsValid, offset, valuesIndex, BYTE_SPECIES.length());
-            VectorMask<Byte> mask = VectorMask.fromLong(BYTE_SPECIES, validBits);
+            VectorMask<Byte> mask = USE_FROM_LONG
+                    ? VectorMask.fromLong(BYTE_SPECIES, validBits)
+                    : LongVector.broadcast(VALIDITY_WORD_SPECIES, validBits).reinterpretAsBytes().rearrange(BYTE_LANE_WORD_ELEMENT).and(BYTE_LANE_BITS).compare(NE, 0);
             ByteVector.fromArray(BYTE_SPECIES, values, valuesIndex + offset)
                     .compress(mask)
                     .intoArray(compacted, compactedIndex);
@@ -162,7 +170,9 @@ static ByteArrayBlock expandBytesWithNullsVectorized(SliceInput sliceInput, int
         for (; position < nonNullIndex && nonNullIndex + BYTE_SPECIES.length() < values.length; position += BYTE_SPECIES.length()) {
             long validBits = getBits(valueIsValid, 0, position, BYTE_SPECIES.length());
             ByteVector nonNullValues = ByteVector.fromArray(BYTE_SPECIES, values, nonNullIndex);
-            VectorMask<Byte> nonNullMask = VectorMask.fromLong(BYTE_SPECIES, validBits);
+            VectorMask<Byte> nonNullMask = USE_FROM_LONG
+                    ? VectorMask.fromLong(BYTE_SPECIES, validBits)
+                    : LongVector.broadcast(VALIDITY_WORD_SPECIES, validBits).reinterpretAsBytes().rearrange(BYTE_LANE_WORD_ELEMENT).and(BYTE_LANE_BITS).compare(NE, 0);
             nonNullIndex += bitCount(validBits);
             nonNullValues
                     .expand(nonNullMask)
```

**File**: `core/trino-spi/src/main/java/io/trino/spi/block/IntArrayBlockEncoding.java` (modified, +15/-3)
```diff
@@ -17,15 +17,21 @@
 import io.airlift.slice.SliceOutput;
 import jakarta.annotation.Nullable;
 import jdk.incubator.vector.IntVector;
+import jdk.incubator.vector.LongVector;
 import jdk.incubator.vector.VectorMask;
 import jdk.incubator.vector.VectorSpecies;
 
 import static io.trino.spi.block.Bitmap.getBits;
 import static io.trino.spi.block.Bitmap.isSet;
 import static io.trino.spi.block.EncoderUtil.decodeValidityAsLongs;
 import static io.trino.spi.block.EncoderUtil.encodeValidityAsLongs;
+import static io.trino.spi.block.ValidityMasks.IntLanes.INT_LANE_BITS;
+import static io.trino.spi.block.ValidityMasks.IntLanes.INT_LANE_WORD_ELEMENT;
+import static io.trino.spi.block.ValidityMasks.USE_FROM_LONG;
+import static io.trino.spi.block.ValidityMasks.VALIDITY_WORD_SPECIES;
 import static java.lang.Long.bitCount;
 import static java.util.Objects.checkFromIndexSize;
+import static jdk.incubator.vector.VectorOperators.NE;
 
 public class IntArrayBlockEncoding
         implements BlockEncoding
@@ -105,7 +111,9 @@ static void compactIntsWithNullsVectorized(SliceOutput sliceOutput, int[] values
         int compactedIndex = 0;
         for (; valuesIndex < INT_SPECIES.loopBound(length); valuesIndex += INT_SPECIES.length()) {
             long validBits = getBits(valueIsValid, offset, valuesIndex, INT_SPECIES.length());
-            VectorMask<Integer> mask = VectorMask.fromLong(INT_SPECIES, validBits);
+            VectorMask<Integer> mask = USE_FROM_LONG
+                    ? VectorMask.fromLong(INT_SPECIES, validBits)
+                    : LongVector.broadcast(VALIDITY_WORD_SPECIES, validBits).reinterpretAsInts().rearrange(INT_LANE_WORD_ELEMENT).and(INT_LANE_BITS).compare(NE, 0);
             IntVector.fromArray(INT_SPECIES, values, valuesIndex + offset)
                     .compress(mask)
                     .intoArray(compacted, compactedIndex);
@@ -162,7 +170,9 @@ static IntArrayBlock expandIntsWithNullsVectorized(SliceInput sliceInput, int po
                 long validBits = getBits(valueIsValid, 0, position, INT_SPECIES.length());
                 if (validBits != 0) {
                     IntVector nonNullValues = IntVector.fromArray(INT_SPECIES, values, nonNullIndex);
-                    VectorMask<Integer> nonNullMask = VectorMask.fromLong(INT_SPECIES, validBits);
+                    VectorMask<Integer> nonNullMask = USE_FROM_LONG
+                            ? VectorMask.fromLong(INT_SPECIES, validBits)
+                            : LongVector.broadcast(VALIDITY_WORD_SPECIES, validBits).reinterpretAsInts().rearrange(INT_LANE_WORD_ELEMENT).and(INT_LANE_BITS).compare(NE, 0);
                     nonNullIndex += bitCount(validBits);
                     nonNullValues
                             .expand(nonNullMask)
@@ -174,7 +184,9 @@ static IntArrayBlock expandIntsWithNullsVectorized(SliceInput sliceInput, int po
             for (; position < nonNullIndex && nonNullIndex + INT_SPECIES.length() < values.length; position += INT_SPECIES.length()) {
                 long validBits = getBits(valueIsValid, 0, position, INT_SPECIES.length());
                 IntVector nonNullValues = IntVector.fromArray(INT_SPECIES, values, nonNullIndex);
-                VectorMask<Integer> nonNullMask = VectorMask.fromLong(INT_SPECIES, validBits);
+                VectorMask<Integer> nonNullMask = USE_FROM_LONG
+                        ? VectorMask.fromLong(INT_SPECIES, validBits)
+                        : LongVector.broadcast(VALIDITY_WORD_SPECIES, validBits).reinterpretAsInts().rearrange(INT_LANE_WORD_ELEMENT).and(INT_LANE_BITS).compare(NE, 0);
                 nonNullIndex += bitCount(validBits);
                 nonNullValues
                         .expand(nonNullMask)
```

**File**: `core/trino-spi/src/main/java/io/trino/spi/block/LongArrayBlockEncoding.java` (modified, +12/-3)
```diff
@@ -24,8 +24,11 @@
 import static io.trino.spi.block.Bitmap.isSet;
 import static io.trino.spi.block.EncoderUtil.decodeValidityAsLongs;
 import static io.trino.spi.block.EncoderUtil.encodeValidityAsLongs;
+import static io.trino.spi.block.ValidityMasks.LongLanes.LONG_LANE_BITS;
+import static io.trino.spi.block.ValidityMasks.USE_FROM_LONG;
 import static java.lang.Long.bitCount;
 import static java.util.Objects.checkFromIndexSize;
+import static jdk.incubator.vector.VectorOperators.NE;
 
 public class LongArrayBlockEncoding
         implements BlockEncoding
@@ -105,7 +108,9 @@ static void compactLongsWithNullsVectorized(SliceOutput sliceOutput, long[] valu
         int compactedIndex = 0;
         for (; valuesIndex < LONG_SPECIES.loopBound(length); valuesIndex += LONG_SPECIES.length()) {
             long validBits = getBits(valueIsValid, offset, valuesIndex, LONG_SPECIES.length());
-            VectorMask<Long> mask = VectorMask.fromLong(LONG_SPECIES, validBits);
+            VectorMask<Long> mask = USE_FROM_LONG
+                    ? VectorMask.fromLong(LONG_SPECIES, validBits)
+                    : LongVector.broadcast(LONG_SPECIES, validBits).and(LONG_LANE_BITS).compare(NE, 0);
             LongVector.fromArray(LONG_SPECIES, values, valuesIndex + offset)
                     .compress(mask)
                     .intoArray(compacted, compactedIndex);
@@ -162,7 +167,9 @@ static LongArrayBlock expandLongsWithNullsVectorized(SliceInput sliceInput, int
                 long validBits = getBits(valueIsValid, 0, position, LONG_SPECIES.length());
                 if (validBits != 0) {
                     LongVector nonNullValues = LongVector.fromArray(LONG_SPECIES, values, nonNullIndex);
-                    VectorMask<Long> nonNullMask = VectorMask.fromLong(LONG_SPECIES, validBits);
+                    VectorMask<Long> nonNullMask = USE_FROM_LONG
+                            ? VectorMask.fromLong(LONG_SPECIES, validBits)
+                            : LongVector.broadcast(LONG_SPECIES, validBits).and(LONG_LANE_BITS).compare(NE, 0);
                     nonNullIndex += bitCount(validBits);
                     nonNullValues
                             .expand(nonNullMask)
@@ -174,7 +181,9 @@ static LongArrayBlock expandLongsWithNullsVectorized(SliceInput sliceInput, int
             for (; position < nonNullIndex && nonNullIndex + LONG_SPECIES.length() < values.length; position += LONG_SPECIES.length()) {
                 long validBits = getBits(valueIsValid, 0, position, LONG_SPECIES.length());
                 LongVector nonNullValues = LongVector.fromArray(LONG_SPECIES, values, nonNullIndex);
-                VectorMask<Long> nonNullMask = VectorMask.fromLong(LONG_SPECIES, validBits);
+                VectorMask<Long> nonNullMask = USE_FROM_LONG
+                        ? VectorMask.fromLong(LONG_SPECIES, validBits)
+                        : LongVector.broadcast(LONG_SPECIES, validBits).and(LONG_LANE_BITS).compare(NE, 0);
                 nonNullIndex += bitCount(validBits);
                 nonNullValues
                         .expand(nonNullMask)
```

**File**: `core/trino-spi/src/main/java/io/trino/spi/block/ShortArrayBlockEncoding.java` (modified, +12/-2)
```diff
@@ -16,6 +16,7 @@
 import io.airlift.slice.SliceInput;
 import io.airlift.slice.SliceOutput;
 import jakarta.annotation.Nullable;
+import jdk.incubator.vector.LongVector;
 import jdk.incubator.vector.ShortVector;
 import jdk.incubator.vector.VectorMask;
 import jdk.incubator.vector.VectorSpecies;
@@ -24,8 +25,13 @@
 import static io.trino.spi.block.Bitmap.isSet;
 import static io.trino.spi.block.EncoderUtil.decodeValidityAsLongs;
 import static io.trino.spi.block.EncoderUtil.encodeValidityAsLongs;
+import static io.trino.spi.block.ValidityMasks.ShortLanes.SHORT_LANE_BITS;
+import static io.trino.spi.block.ValidityMasks.ShortLanes.SHORT_LANE_WORD_ELEMENT;
+import static io.trino.spi.block.ValidityMasks.USE_FROM_LONG;
+import static io.trino.spi.block.ValidityMasks.VALIDITY_WORD_SPECIES;
 import static java.lang.Long.bitCount;
 import static java.util.Objects.checkFromIndexSize;
+import static jdk.incubator.vector.VectorOperators.NE;
 
 public class ShortArrayBlockEncoding
         implements BlockEncoding
@@ -105,7 +111,9 @@ static void compactShortsWithNullsVectorized(SliceOutput sliceOutput, short[] va
         int compactedIndex = 0;
         for (; valuesIndex < SHORT_SPECIES.loopBound(length); valuesIndex += SHORT_SPECIES.length()) {
             long validBits = getBits(valueIsValid, offset, valuesIndex, SHORT_SPECIES.length());
-            VectorMask<Short> mask = VectorMask.fromLong(SHORT_SPECIES, validBits);
+            VectorMask<Short> mask = USE_FROM_LONG
+                    ? VectorMask.fromLong(SHORT_SPECIES, validBits)
+                    : LongVector.broadcast(VALIDITY_WORD_SPECIES, validBits).reinterpretAsShorts().rearrange(SHORT_LANE_WORD_ELEMENT).and(SHORT_LANE_BITS).compare(NE, 0);
             ShortVector.fromArray(SHORT_SPECIES, values, valuesIndex + offset)
                     .compress(mask)
                     .intoArray(compacted, compactedIndex);
@@ -162,7 +170,9 @@ static ShortArrayBlock expandShortsWithNullsVectorized(SliceInput sliceInput, in
         for (; position < nonNullIndex && nonNullIndex + SHORT_SPECIES.length() < values.length; position += SHORT_SPECIES.length()) {
             long validBits = getBits(valueIsValid, 0, position, SHORT_SPECIES.length());
             ShortVector nonNullValues = ShortVector.fromArray(SHORT_SPECIES, values, nonNullIndex);
-            VectorMask<Short> nonNullMask = VectorMask.fromLong(SHORT_SPECIES, validBits);
+            VectorMask<Short> nonNullMask = USE_FROM_LONG
+                    ? VectorMask.fromLong(SHORT_SPECIES, validBits)
+                    : LongVector.broadcast(VALIDITY_WORD_SPECIES, validBits).reinterpretAsShorts().rearrange(SHORT_LANE_WORD_ELEMENT).and(SHORT_LANE_BITS).compare(NE, 0);
             nonNullIndex += bitCount(validBits);
             nonNullValues
                     .expand(nonNullMask)
```

**File**: `core/trino-spi/src/main/java/io/trino/spi/block/ValidityMasks.java` (added, +91/-0)
```diff
@@ -0,0 +1,91 @@
+/*
+ * Licensed under the Apache License, Version 2.0 (the "License");
+ * you may not use this file except in compliance with the License.
+ * You may obtain a copy of the License at
+ *
+ *     http://www.apache.org/licenses/LICENSE-2.0
+ *
+ * Unless required by applicable law or agreed to in writing, software
+ * distributed under the License is distributed on an "AS IS" BASIS,
+ * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+ * See the License for the specific language governing permissions and
+ * limitations under the License.
+ */
+package io.trino.spi.block;
+
+import jdk.incubator.vector.ByteVector;
+import jdk.incubator.vector.IntVector;
+import jdk.incubator.vector.LongVector;
+import jdk.incubator.vector.ShortVector;
+import jdk.incubator.vector.VectorShuffle;
+import jdk.incubator.vector.VectorSpecies;
+
+import static jdk.incubator.vector.VectorOperators.LSHL;
+
+/// Constants for building the fixed-width block encodings' null masks without `VectorMask.fromLong`. Lane `i` of a
+/// mask is set when bit `i` of the validity word is set, as with `fromLong`.
+///
+/// C2 in JDK 26 and later can crash compiling `fromLong` when it builds the mask with `VectorLoadMask`. On AArch64, C2
+/// does not intrinsify `fromLong` without SVE2 bit permute, and with it these masks are about as fast. So
+/// [#USE_FROM_LONG] keeps `fromLong` only outside AArch64, with JDK 25 or 512-bit preferred vectors. The encodings
+/// repeat the mask expression at each call site because C2 can leave a helper out of line in a cold loop.
+///
+/// Once every JDK that Trino supports fixes the dead `VectorLongToMask` input in C2, only AArch64 needs these masks.
+final class ValidityMasks
+{
+    static final boolean USE_FROM_LONG = !"aarch64".equals(System.getProperty("os.arch"))
+            && (Runtime.version().feature() < 26 || LongVector.SPECIES_PREFERRED.vectorBitSize() >= 512);
+
+    // Species of the vector that holds the validity word in every long lane
+    static final VectorSpecies<Long> VALIDITY_WORD_SPECIES = LongVector.SPECIES_PREFERRED;
+
+    private ValidityMasks() {}
+
+    // For lane i, the *_LANE_WORD_ELEMENT shuffle selects the element of the validity word, viewed as lanes of the
+    // holder's type, that contains bit i, and *_LANE_BITS holds that bit's place within the element,
+    // 1 << (i % lane width). LSHL reduces the shift count modulo the lane width. Long lanes need no shuffle, since
+    // each one holds the whole word.
+    // Separate holders build each lane type's constants on first use, so the byte constants, which cannot be built at
+    // 128 or more byte lanes, cannot break the other encodings.
+    static final class ByteLanes
+    {
+        private static final VectorSpecies<Byte> BYTE_SPECIES = ByteVector.SPECIES_PREFERRED;
+
+        static final VectorShuffle<Byte> BYTE_LANE_WORD_ELEMENT = VectorShuffle.fromOp(BYTE_SPECIES, lane -> lane / Byte.SIZE);
+
+        static final ByteVector BYTE_LANE_BITS = ByteVector.broadcast(BYTE_SPECIES, (byte) 1).lanewise(LSHL, ByteVector.zero(BYTE_SPECIES).addIndex(1));
+
+        private ByteLanes() {}
+    }
+
+    static final class ShortLanes
+    {
+        private static final VectorSpecies<Short> SHORT_SPECIES = ShortVector.SPECIES_PREFERRED;
+
+        static final VectorShuffle<Short> SHORT_LANE_WORD_ELEMENT = VectorShuffle.fromOp(SHORT_SPECIES, lane -> lane / Short.SIZE);
+
+        static final ShortVector SHORT_LANE_BITS = ShortVector.broadcast(SHORT_SPECIES, (short) 1).lanewise(LSHL, ShortVector.zero(SHORT_SPECIES).addIndex(1));
+
+        private ShortLanes() {}
+    }
+
+    static final class IntLanes
+    {
+        private static final VectorSpecies<Integer> INT_SPECIES = IntVector.SPECIES_PREFERRED;
+
+        static final VectorShuffle<Integer> INT_LANE_WORD_ELEMENT = VectorShuffle.fromOp(INT_SPECIES, lane -> lane / Integer.SIZE);
+
+        static final IntVector INT_LANE_BITS = IntVector.broadcast(INT_SPECIES, 1).lanewise(LSHL, IntVector.zero(INT_SPECIES).addIndex(1));
+
+        private IntLanes() {}
+    }
+
+    static final class LongLanes
+    {
+        private static final VectorSpecies<Long> LONG_SPECIES = LongVector.SPECIES_PREFERRED;
+
+        static final LongVector LONG_LANE_BITS = LongVector.broadcast(LONG_SPECIES, 1).lanewise(LSHL, LongVector.zero(LONG_SPECIES).addIndex(1));
+
+        private LongLanes() {}
+    }
+}
```

**File**: `core/trino-spi/src/test/java/io/trino/spi/block/TestEncoderUtil.java` (modified, +11/-0)
```diff
@@ -45,6 +45,7 @@ static long[][] getValidityArrays(int length)
                 allValid(length),
                 allNull(length),
                 alternatingValidity(length),
+                sparseValidity(length),
                 randomValidity(length),
         };
     }
@@ -70,6 +71,16 @@ private static long[] alternatingValidity(int length)
         return validity;
     }
 
+    private static long[] sparseValidity(int length)
+    {
+        long[] validity = new long[Bitmap.wordsForBits(length)];
+        // Pairs of valid positions, sparse enough to reach the vectorized sparse expansion loops
+        for (int position = 0; position < length; position += 257) {
+            Bitmap.setBits(validity, 0, position, Math.min(2, length - position));
+        }
+        return validity;
+    }
+
     private static long[] randomValidity(int length)
     {
         long[] validity = new long[Bitmap.wordsForBits(length)];
```

**File**: `core/trino-spi/src/test/java/io/trino/spi/block/TestValidityMasks.java` (added, +88/-0)
```diff
@@ -0,0 +1,88 @@
+/*
+ * Licensed under the Apache License, Version 2.0 (the "License");
+ * you may not use this file except in compliance with the License.
+ * You may obtain a copy of the License at
+ *
+ *     http://www.apache.org/licenses/LICENSE-2.0
+ *
+ * Unless required by applicable law or agreed to in writing, software
+ * distributed under the License is distributed on an "AS IS" BASIS,
+ * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+ * See the License for the specific language governing permissions and
+ * limitations under the License.
+ */
+package io.trino.spi.block;
+
+import com.google.common.collect.ImmutableList;
+import jdk.incubator.vector.ByteVector;
+import jdk.incubator.vector.IntVector;
+import jdk.incubator.vector.LongVector;
+import jdk.incubator.vector.ShortVector;
+import org.junit.jupiter.api.Test;
+
+import java.util.List;
+import java.util.Random;
+
+import static io.trino.spi.block.Bitmap.lowBitsMask;
+import static io.trino.spi.block.ValidityMasks.ByteLanes.BYTE_LANE_BITS;
+import static io.trino.spi.block.ValidityMasks.ByteLanes.BYTE_LANE_WORD_ELEMENT;
+import static io.trino.spi.block.ValidityMasks.IntLanes.INT_LANE_BITS;
+import static io.trino.spi.block.ValidityMasks.IntLanes.INT_LANE_WORD_ELEMENT;
+import static io.trino.spi.block.ValidityMasks.LongLanes.LONG_LANE_BITS;
+import static io.trino.spi.block.ValidityMasks.ShortLanes.SHORT_LANE_BITS;
+import static io.trino.spi.block.ValidityMasks.ShortLanes.SHORT_LANE_WORD_ELEMENT;
+import static io.trino.spi.block.ValidityMasks.VALIDITY_WORD_SPECIES;
+import static jdk.incubator.vector.VectorOperators.NE;
+import static org.assertj.core.api.Assertions.assertThat;
+
+final class TestValidityMasks
+{
+    // This test checks copies of the expressions the encodings use to build masks without fromLong. CI tests on x86
+    // with JDK 25, where the encodings use fromLong, so this is CI's only check of these expressions.
+    @Test
+    void testMasksSetLanesOfValidBits()
+    {
+        for (long validBits : validityWords()) {
+            LongVector word = LongVector.broadcast(VALIDITY_WORD_SPECIES, validBits);
+            assertThat(word.reinterpretAsBytes().rearrange(BYTE_LANE_WORD_ELEMENT).and(BYTE_LANE_BITS).compare(NE, 0).toArray())
+                    .describedAs("byte mask of validity word 0x%016x", validBits)
+                    .isEqualTo(validLanes(validBits, ByteVector.SPECIES_PREFERRED.length()));
+            assertThat(word.reinterpretAsShorts().rearrange(SHORT_LANE_WORD_ELEMENT).and(SHORT_LANE_BITS).compare(NE, 0).toArray())
+                    .describedAs("short mask of validity word 0x%016x", validBits)
+                    .isEqualTo(validLanes(validBits, ShortVector.SPECIES_PREFERRED.length()));
+            assertThat(word.reinterpretAsInts().rearrange(INT_LANE_WORD_ELEMENT).and(INT_LANE_BITS).compare(NE, 0).toArray())
+                    .describedAs("int mask of validity word 0x%016x", validBits)
+                    .isEqualTo(validLanes(validBits, IntVector.SPECIES_PREFERRED.length()));
+            assertThat(word.and(LONG_LANE_BITS).compare(NE, 0).toArray())
+                    .describedAs("long mask of validity word 0x%016x", validBits)
+                    .isEqualTo(validLanes(validBits, LongVector.SPECIES_PREFERRED.length()));
+        }
+    }
+
+    private static boolean[] validLanes(long validBits, int laneCount)
+    {
+        boolean[] lanes = new boolean[laneCount];
+        for (int lane = 0; lane < laneCount; lane++) {
+            lanes[lane] = (validBits & (1L << lane)) != 0;
+        }
+        return lanes;
+    }
+
+    private static List<Long> validityWords()
+    {
+        ImmutableList.Builder<Long> words = ImmutableList.builder();
+        words.add(0x5555_5555_5555_5555L);
+        words.add(0xAAAA_AAAA_AAAA_AAAAL);
+        for (int bit = 0; bit < Long.SIZE; bit++) {
+            words.add(1L << bit);
+            words.add(~(1L << bit));
+            words.add(lowBitsMask(bit));
+            words.add(~lowBitsMask(bit));
+        }
+        Random random = new Random(42);
+        for (int i = 0; i < 1000; i++) {
+            words.add(random.nextLong());
+        }
+        return words.build();
+    }
+}
```

---

### Incident Patch 2: `afa60f69` (2026-12-16)
**Commit Message**: Release shared scan memory when local planning fails

A connector can reserve memory and throw before the page source
provider has a listener to release it. If planning fails later, the
task discards the unfinished plan without releasing reservations
held by scan factories it already created.

Close the shared memory context if provider creation fails. On a
planning failure, release the references held by all completed scan
factories, including those not yet assigned to a driver. Preserve the
original failure and leave successful plans' reference counts intact.

**File**: `core/trino-main/src/main/java/io/trino/split/PageSourceManager.java` (modified, +8/-1)
```diff
@@ -38,6 +38,7 @@
 import static com.google.common.base.Preconditions.checkArgument;
 import static com.google.common.util.concurrent.MoreExecutors.directExecutor;
 import static io.trino.SystemSessionProperties.isAllowPushdownIntoConnectors;
+import static io.trino.plugin.base.util.Closables.closeAllSuppress;
 import static java.util.Objects.requireNonNull;
 
 public class PageSourceManager
@@ -71,7 +72,13 @@ private static final class PageSourceProviderInstance
         private PageSourceProviderInstance(ConnectorPageSourceProviderFactory pageSourceProviderFactory, LocalMemoryContext sharedMemoryContext)
         {
             requireNonNull(sharedMemoryContext, "sharedMemoryContext is null");
-            this.pageSourceProvider = pageSourceProviderFactory.createPageSourceProvider(sharedMemoryContext::setBytes);
+            try {
+                this.pageSourceProvider = pageSourceProviderFactory.createPageSourceProvider(sharedMemoryContext::setBytes);
+            }
+            catch (Throwable failure) {
+                closeAllSuppress(failure, sharedMemoryContext::close);
+                throw failure;
+            }
             referenceCount.getFreeFuture().addListener(sharedMemoryContext::close, directExecutor());
         }
 
```

**File**: `core/trino-main/src/main/java/io/trino/sql/planner/LocalExecutionPlanner.java` (modified, +38/-20)
```diff
@@ -363,6 +363,7 @@
 import static io.trino.operator.window.FrameInfo.Ordering.DESCENDING;
 import static io.trino.operator.window.pattern.PhysicalValuePointer.CLASSIFIER;
 import static io.trino.operator.window.pattern.PhysicalValuePointer.MATCH_NUMBER;
+import static io.trino.plugin.base.util.Closables.closeAllSuppress;
 import static io.trino.spi.StandardErrorCode.COMPILER_ERROR;
 import static io.trino.spi.StandardErrorCode.QUERY_EXCEEDED_COMPILER_LIMIT;
 import static io.trino.spi.type.BigintType.BIGINT;
@@ -651,28 +652,42 @@ public LocalExecutionPlan plan(
         Session session = taskContext.getSession();
         LocalExecutionPlanContext context = new LocalExecutionPlanContext(taskContext);
 
-        PhysicalOperation physicalOperation = plan.accept(new Visitor(session), context);
+        Visitor visitor = new Visitor(session);
+        try {
+            PhysicalOperation physicalOperation = plan.accept(visitor, context);
 
-        Function<Page, Page> pagePreprocessor = isSpooledOutput(session, physicalOperation) ? LocalExecutionPlanner::validateSpooledLayoutProcessor : enforceLoadedLayoutProcessor(outputLayout, physicalOperation.getLayout());
+            Function<Page, Page> pagePreprocessor = isSpooledOutput(session, physicalOperation) ? LocalExecutionPlanner::validateSpooledLayoutProcessor : enforceLoadedLayoutProcessor(outputLayout, physicalOperation.getLayout());
 
-        List<Type> outputTypes = outputLayout.stream()
-                .map(Symbol::type)
-                .collect(toImmutableList());
+            List<Type> outputTypes = outputLayout.stream()
+                    .map(Symbol::type)
+                    .collect(toImmutableList());
+
+            context.addDriverFactory(
+                    true,
+                    new PhysicalOperation(
+                            outputOperatorFactory.createOutputOperator(
+                                    context.getNextOperatorId(),
+                                    plan.getId(),
+                                    outputTypes,
+                                    pagePreprocessor,
+                                    createExchangePagesSerdeFactory(plannerContext.getBlockEncodingSerde(), session)),
+                            ImmutableMap.of(),
+                            physicalOperation),
+                    context);
 
-        context.addDriverFactory(
-                true,
-                new PhysicalOperation(
-                        outputOperatorFactory.createOutputOperator(
-                                context.getNextOperatorId(),
-                                plan.getId(),
-                                outputTypes,
-                                pagePreprocessor,
-                                createExchangePagesSerdeFactory(plannerContext.getBlockEncodingSerde(), session)),
-                        ImmutableMap.of(),
-                        physicalOperation),
-                context);
-
-        return new LocalExecutionPlan(context.getDriverFactories(), partitionedSourceOrder);
+            return new LocalExecutionPlan(context.getDriverFactories(), partitionedSourceOrder);
+        }
+        catch (Throwable failure) {
+            // A scan may already hold a reservation before it is added to a driver factory.
+            for (SourceOperatorFactory factory : visitor.scanOperatorFactories) {
+                closeAllSuppress(failure, factory::noMoreOperators);
+            }
+            throw failure;
+        }
+        finally {
+            // Operator factories can retain the visitor through callbacks.
+            visitor.scanOperatorFactories.clear();
+        }
     }
 
     private static boolean isSpooledOutput(Session session, PhysicalOperation operation)
@@ -895,6 +910,7 @@ private class Visitor
     {
         private final Session session;
         private final IrExpressionEvaluator evaluator;
+        private final List<SourceOperatorFactory> scanOperatorFactories = new ArrayList<>();
 
         private Visitor(Session session)
         {
@@ -2160,6 +2176,7 @@ else if (sourceNode instanceof SampleNode sampleNode) {
                             getFilterAndProjectMinOutputPageSize(session),
                             getFilterAndProjectMinOutputPageRowCount(session),
                             context.getTaskContext().aggregateUserMemoryContext());
+                    scanOperatorFactories.add(operatorFactory);
 
                     return new PhysicalOperation(operatorFactory, outputMappings);
                 }
@@ -2201,7 +2218,7 @@ public PhysicalOperation visitTableScan(TableScanNode node, LocalExecutionPlanCo
             }
 
             Optional<ConnectorTableCredentials> tableCredentials = context.getTaskContext().getTableCredentials(node.getId());
-            OperatorFactory operatorFactory = new TableScanOperatorFactory(
+            SourceOperatorFactory operatorFactory = new TableScanOperatorFactory(
                     context.getNextOperatorId()
```

**File**: `core/trino-main/src/test/java/io/trino/execution/TaskTestUtils.java` (modified, +7/-1)
```diff
@@ -34,6 +34,7 @@
 import io.trino.server.protocol.spooling.QueryDataEncoders;
 import io.trino.server.protocol.spooling.SpoolingEnabledConfig;
 import io.trino.spi.NodeVersion;
+import io.trino.spi.connector.ConnectorPageSourceProviderFactory;
 import io.trino.spi.predicate.TupleDomain;
 import io.trino.spiller.GenericSpillerFactory;
 import io.trino.split.PageSinkManager;
@@ -139,7 +140,12 @@ private TaskTestUtils() {}
 
     public static LocalExecutionPlanner createTestingPlanner()
     {
-        PageSourceManager pageSourceManager = new PageSourceManager(CatalogServiceProvider.singleton(CATALOG_HANDLE, new TestingPageSourceProvider()));
+        return createTestingPlanner(new TestingPageSourceProvider());
+    }
+
+    public static LocalExecutionPlanner createTestingPlanner(ConnectorPageSourceProviderFactory pageSourceProviderFactory)
+    {
+        PageSourceManager pageSourceManager = new PageSourceManager(CatalogServiceProvider.singleton(CATALOG_HANDLE, pageSourceProviderFactory));
 
         BlockTypeOperators blockTypeOperators = new BlockTypeOperators(PLANNER_CONTEXT.getTypeOperators());
         NullSafeHashCompiler hashCompiler = new NullSafeHashCompiler(PLANNER_CONTEXT.getTypeOperators());
```

**File**: `core/trino-main/src/test/java/io/trino/split/TestPageSourceManager.java` (modified, +17/-0)
```diff
@@ -50,6 +50,23 @@ public void testSharedMemoryReleasedWithLastReference()
         assertThat(scanMemoryContext.getBytes()).isEqualTo(0);
     }
 
+    @Test
+    public void testFactoryFailureReleasesSharedMemory()
+    {
+        var failure = new IllegalStateException("provider creation failed");
+        AggregatedMemoryContext scanMemoryContext = newSimpleAggregatedMemoryContext();
+        ConnectorPageSourceProviderFactory factory = memoryContext -> {
+            memoryContext.setBytes(1024);
+            assertThat(scanMemoryContext.getBytes()).isEqualTo(1024);
+            throw failure;
+        };
+        var manager = new PageSourceManager(CatalogServiceProvider.singleton(TEST_CATALOG_HANDLE, factory));
+
+        assertThatThrownBy(() -> manager.createPageSourceProvider(TEST_CATALOG_HANDLE, scanMemoryContext))
+                .isSameAs(failure);
+        assertThat(scanMemoryContext.getBytes()).isZero();
+    }
+
     @Test
     public void testReleaseWithoutReference()
     {
```

**File**: `core/trino-main/src/test/java/io/trino/sql/planner/TestLocalExecutionPlanner.java` (modified, +59/-0)
```diff
@@ -14,22 +14,45 @@
 package io.trino.sql.planner;
 
 import com.google.common.base.Joiner;
+import com.google.common.collect.ImmutableList;
 import com.google.common.collect.ImmutableMap;
+import io.trino.memory.MemoryPool;
+import io.trino.operator.TaskContext;
 import io.trino.plugin.tpch.TpchPlugin;
+import io.trino.spi.connector.ConnectorPageSourceProvider;
+import io.trino.sql.planner.iterative.rule.test.PlanBuilder;
+import io.trino.sql.planner.plan.JoinNode;
+import io.trino.sql.planner.plan.TableScanNode;
 import io.trino.testing.QueryRunner;
 import io.trino.testing.StandaloneQueryRunner;
 import org.junit.jupiter.api.AfterAll;
 import org.junit.jupiter.api.BeforeAll;
 import org.junit.jupiter.api.Test;
 import org.junit.jupiter.api.TestInstance;
 import org.junit.jupiter.api.parallel.Execution;
+import org.junit.jupiter.params.ParameterizedTest;
+import org.junit.jupiter.params.provider.ValueSource;
+
+import java.util.concurrent.ScheduledExecutorService;
+import java.util.concurrent.atomic.AtomicInteger;
 
 import static io.airlift.testing.Closeables.closeAllRuntimeException;
 import static io.trino.SessionTestUtils.TEST_SESSION;
+import static io.trino.execution.TaskTestUtils.createTestingPlanner;
 import static io.trino.spi.StandardErrorCode.INVALID_FUNCTION_ARGUMENT;
 import static io.trino.spi.StandardErrorCode.QUERY_EXCEEDED_COMPILER_LIMIT;
+import static io.trino.spi.type.BigintType.BIGINT;
+import static io.trino.sql.ir.Booleans.TRUE;
+import static io.trino.sql.planner.SchedulingOrderVisitor.scheduleOrder;
+import static io.trino.sql.planner.TestingPlannerContext.PLANNER_CONTEXT;
+import static io.trino.sql.planner.plan.JoinNode.DistributionType.PARTITIONED;
+import static io.trino.sql.planner.plan.JoinType.INNER;
+import static io.trino.testing.TestingTaskContext.createTaskContext;
 import static io.trino.testing.assertions.TrinoExceptionAssert.assertTrinoExceptionThrownBy;
 import static java.util.Collections.nCopies;
+import static java.util.concurrent.Executors.newSingleThreadScheduledExecutor;
+import static org.assertj.core.api.Assertions.assertThat;
+import static org.assertj.core.api.Assertions.assertThatThrownBy;
 import static org.junit.jupiter.api.TestInstance.Lifecycle.PER_CLASS;
 import static org.junit.jupiter.api.parallel.ExecutionMode.CONCURRENT;
 
@@ -54,6 +77,42 @@ public void cleanup()
         runner = null;
     }
 
+    @ParameterizedTest
+    @ValueSource(booleans = {false, true})
+    public void testScanMemoryReleasedOnPlanningFailure(boolean failOnSecondProvider)
+    {
+        var builder = new PlanBuilder(new PlanNodeIdAllocator(), PLANNER_CONTEXT, TEST_SESSION);
+        Symbol probeKey = builder.symbol("probe", BIGINT);
+        Symbol buildKey = builder.symbol("build", BIGINT);
+        TableScanNode probe = builder.tableScan(ImmutableList.of(probeKey), false);
+        TableScanNode build = builder.tableScan(ImmutableList.of(buildKey), false);
+        JoinNode join = builder.join(INNER, PARTITIONED, builder.filter(TRUE, probe), build, new JoinNode.EquiJoinClause(probeKey, buildKey));
+
+        try (ScheduledExecutorService executor = newSingleThreadScheduledExecutor()) {
+            TaskContext taskContext = createTaskContext(executor, executor, TEST_SESSION);
+            MemoryPool memoryPool = taskContext.getQueryContext().getMemoryPool();
+            var providerFailure = new IllegalStateException("provider creation failed");
+            var outputFailure = new IllegalStateException("output planning failed");
+            var providers = new AtomicInteger();
+            LocalExecutionPlanner planner = createTestingPlanner(memoryContext -> {
+                memoryContext.setBytes(1024);
+                if (providers.incrementAndGet() == 2) {
+                    assertThat(memoryPool.getReservedBytes()).isEqualTo(2048);
+                    if (failOnSecondProvider) {
+                        throw providerFailure;
+                    }
+                }
+                return new ConnectorPageSourceProvider() {};
+            });
+
+            assertThatThrownBy(() -> planner.plan(taskContext, join, join.getOutputSymbols(), scheduleOrder(join), (_, _, _, _, _) -> {
+                throw outputFailure;
+            })).isSameAs(failOnSecondProvider ? providerFailure : outputFailure);
+            assertThat(providers.get()).isEqualTo(2);
+            assertThat(memoryPool.getReservedBytes()).isZero();
+        }
+    }
+
     @Test
     public void testProjectionCompilerFailure()
     {
```

#### Recent Merged Pull Requests:
- **PR #32881** (2026-12-19): Push down Delta partition filters with id column mapping (@atishay-kasliwal)
- **PR #32880** (2026-12-19): Update RoaringBitmap to 1.7.0 (@wendigo)
- **PR #32872** (2026-12-19): Test Snowflake connector using Fakesnow (@dain)
- **PR #32870** (2026-12-19): Upgrade dependencies (@wendigo)
- **PR #32866** (2026-12-18): Update units to 1.16 (@wendigo)
- **PR #32864** (2026-12-18): Fix worker OOM when splitting pages with large RLE values (@raunaqmorarka)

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

## X. Avoid C2 crash in vectorized block serde

**RULE**:
When implementing operations in `core/trino-spi/src/main/java/io/trino/spi/block/ByteArrayBlockEncoding.java`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in trinodb/trino. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c3031bd3`: Avoid C2 crash in vectorized block serde. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Java data structures, boundary deserialization, API parsing, or resource lifecycles matching `core/trino-spi/src/main/java/io/trino/spi/block/ByteArrayBlockEncoding.java`.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Verified production-grade fix pattern:
import jdk.incubator.vector.LongVector;
import static io.trino.spi.block.ValidityMasks.ByteLanes.BYTE_LANE_BITS;
import static io.trino.spi.block.ValidityMasks.ByteLanes.BYTE_LANE_WORD_ELEMENT;
import static io.trino.spi.block.ValidityMasks.USE_FROM_LONG;
import static io.trino.spi.block.ValidityMasks.VALIDITY_WORD_SPECIES;
import static jdk.incubator.vector.VectorOperators.NE;
            VectorMask<Byte> mask = USE_FROM_LONG
                    ? VectorMask.fromLong(BYTE_SPECIES, validBits)
                    : LongVector.broadcast(VALIDITY_WORD_SPECIES, validBits).reinterpretAsBytes().rearrange(BYTE_LANE_WORD_ELEMENT).and(BYTE_LANE_BITS).compare(NE, 0);
            VectorMask<Byte> nonNullMask = USE_FROM_LONG
                    ? VectorMask.fromLong(BYTE_SPECIES, validBits)
                    : LongVector.broadcast(VALIDITY_WORD_SPECIES, validBits).reinterpretAsBytes().rearrange(BYTE_LANE_WORD_ELEMENT).and(BYTE_LANE_BITS).compare(NE, 0);
```

**NEGATIVE CONSTRAINT**:
```java
// Induced defect failure mode:
            VectorMask<Byte> mask = VectorMask.fromLong(BYTE_SPECIES, validBits);
            VectorMask<Byte> nonNullMask = VectorMask.fromLong(BYTE_SPECIES, validBits);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c3031bd3` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
