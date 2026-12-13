# Domain G — Architecture Intelligence: Architecture Intelligence: trinodb-trino-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "trinodb-trino-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T05:59:19.709Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-trinodb-trino-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [trinodb-trino-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T05:59:19.709Z`  
> **Learning ID**: `LEARN-EVO-trinodb-trino-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 74%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from trinodb-trino-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/trinodb-trino-learnings.md`  
> **Source**: github ([https://github.com/trinodb/trino](https://github.com/trinodb/trino))  
> **Source Version**: `0d7327c9`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-13T05:57:41.993Z  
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
> **Harvest Timestamp**: 2026-12-13T05:57:41.987Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `trinodb/trino`
- **Description**: Official repository of Trino, the distributed SQL query engine for big data, formerly known as PrestoSQL (https://trino.io)
- **Primary Language / Ecosystem**: Java
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 13589 stars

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

### Incident Patch 1: `0d7327c9` (2026-11-25)
**Commit Message**: Fix extended CASE matching on unknown predicate

The bytecode for Match looked only at the boolean a WHEN predicate left
on the stack. For a null result that boolean can be true, for example
when it comes from an AND, and the clause was selected. The null flag of
the operand was restored once, before the predicate, so a predicate that
read the operand after something else had cleared the flag saw the Java
default value, or failed with a NullPointerException for object types.

Compile Match as a searched Case over a Let-bound operand. Let restores
the null flag on every read, and Case selects a clause only when its
predicate is true.

**File**: `core/trino-main/src/main/java/io/trino/sql/gen/ExpressionBytecodeCompiler.java` (modified, +0/-10)
```diff
@@ -161,13 +161,6 @@ private BytecodeGeneratorContext generatorContext(Scope scope, Map<String, LetBi
                 lets);
     }
 
-    private static final String TEMP_PREFIX = "$$TEMP$$";
-
-    public static Reference createTempReference(Variable variable, Type type)
-    {
-        return new Reference(type, TEMP_PREFIX + variable.getName());
-    }
-
     @VisibleForTesting
     class Visitor
             extends IrVisitor<BytecodeNode, Context>
@@ -235,9 +228,6 @@ protected BytecodeNode visitReference(Reference node, Context context)
                         .append(generatorContext(context.scope(), context.lets()).wasNull().set(binding.wasNull()))
                         .append(binding.value());
             }
-            if (node.name().startsWith(TEMP_PREFIX)) {
-                return context.scope().getTempVariable(node.name().substring(TEMP_PREFIX.length()));
-            }
             return referenceCompiler.apply(node, context.scope());
         }
 
```

**File**: `core/trino-main/src/main/java/io/trino/sql/gen/MatchCodeGenerator.java` (modified, +24/-69)
```diff
@@ -13,40 +13,36 @@
  */
 package io.trino.sql.gen;
 
-import io.airlift.bytecode.BytecodeBlock;
 import io.airlift.bytecode.BytecodeNode;
-import io.airlift.bytecode.Scope;
-import io.airlift.bytecode.Variable;
-import io.airlift.bytecode.control.IfStatement;
 import io.trino.sql.ir.Bind;
+import io.trino.sql.ir.Case;
 import io.trino.sql.ir.Expression;
 import io.trino.sql.ir.ExpressionRewriter;
 import io.trino.sql.ir.ExpressionTreeRewriter;
 import io.trino.sql.ir.Lambda;
+import io.trino.sql.ir.Let;
 import io.trino.sql.ir.Match;
 import io.trino.sql.ir.MatchClause;
 import io.trino.sql.ir.Reference;
+import io.trino.sql.ir.WhenClause;
 import io.trino.sql.planner.Symbol;
 
 import java.util.HashMap;
 import java.util.List;
 import java.util.Map;
 
-import static io.airlift.bytecode.expression.BytecodeExpressions.constantFalse;
-import static io.trino.sql.gen.ExpressionBytecodeCompiler.createTempReference;
+import static com.google.common.collect.ImmutableList.toImmutableList;
 import static java.util.Objects.requireNonNull;
 
-/// Generates bytecode for [Match]: evaluate the operand once into a temp variable, then test
-/// each clause's lambda body with the parameter resolved to that temp. Single-evaluation of the
-/// operand is the whole reason this node exists separately from a searched [io.trino.sql.ir.Case];
-/// naively substituting the operand into each clause's predicate would re-evaluate it N times and
-/// change semantics for non-deterministic operands such as `random()`.
+/// Generates bytecode for [Match] as a searched [Case] over the operand bound by a [Let]: each
+/// clause's lambda body becomes a condition with the parameter resolved to the binding.
+/// Single-evaluation of the operand is the whole reason [Match] exists separately from a searched
+/// [Case]; naively substituting the operand into each clause's predicate would re-evaluate it N
+/// times and change semantics for non-deterministic operands such as `random()`.
 ///
-/// For SQL three-valued logic, the operand's null state is captured into a separate flag at
-/// evaluation time and restored to `wasNull` before each clause's predicate body runs, so
-/// `WHEN IS NULL` and other null-aware predicates see the operand as null. The temp variable
-/// holds the Java default when the operand was null; predicates that read it should already gate on
-/// `wasNull` (the IR codegen convention) and will produce the right result.
+/// For SQL three-valued logic, [Let] restores the operand's null state to `wasNull` on every read,
+/// so `WHEN IS NULL` and other null-aware predicates see the operand as null, and [Case] selects a
+/// clause only when its predicate is true, not null.
 public class MatchCodeGenerator
         implements BytecodeGenerator
 {
@@ -65,62 +61,22 @@ public MatchCodeGenerator(Match matchExpression)
     @Override
     public BytecodeNode generateExpression(BytecodeGeneratorContext generatorContext)
     {
-        Scope scope = generatorContext.getScope();
-        CallSiteBinder callSiteBinder = generatorContext.getCallSiteBinder();
-
-        BytecodeNode valueBytecode = generatorContext.generate(value);
-        BytecodeNode elseValue = generatorContext.generate(defaultValue);
-
-        Class<?> valueType = callSiteBinder.getAccessibleType(value.type().getJavaType());
-
-        Variable tempVariable = scope.getOrCreateTempVariable(valueType);
-        Variable operandWasNull = scope.getOrCreateTempVariable(boolean.class);
-        Variable wasNull = generatorContext.wasNull();
-
-        BytecodeBlock block = new BytecodeBlock()
-                .append(valueBytecode)
-                // After valueBytecode the operand value (or its java-default placeholder) sits on
-                // the stack and wasNull reflects its nullness. Capture wasNull so each clause can
-                // restore it; storing the value to the temp variable would otherwise leave us with
-                // no record of whether it was null.
-                .append(operandWasNull.set(wasNull))
-                .putVariable(tempVariable)
-                .append(wasNull.set(constantFalse()));
-
-        Reference tempReference = createTempReference(tempVariable, value.type());
-
-        // Build the if/else chain bottom-up because the if-statement builder doesn't support
-        // if/else chains directly; each clause wraps the previously-built bytecode.
-        BytecodeNode chain = elseValue;
-        for (int i = clauses.size() - 1; i >= 0; i--) {
-            MatchClause clause = clauses.get(i);
-            Expression body = inlineBody(clause, tempReference);
-
-            BytecodeBlock condition = new BytecodeBlock()
-                    // Restore the operand's null-ness so the clause's predicate body sees it.
-                    .append(wasNull.set(operandWasNull))
-                    .append(generatorContext.generate(body))
-                    // A null predicate result (SQL three-valued logic) is treated as not-m
```

**File**: `core/trino-main/src/test/java/io/trino/sql/query/TestExtendedCase.java` (modified, +135/-0)
```diff
@@ -287,6 +287,141 @@ WHERE CASE CAST(NULL AS integer) WHEN x THEN false ELSE true END
                 .matches("VALUES CAST(NULL AS integer), 1");
     }
 
+    @Test
+    public void testNullOperandDoesNotMatchUnknownPredicate()
+    {
+        assertThat(assertions.query(
+                """
+                SELECT a,
+                       CASE a
+                            WHEN 0 THEN 'zero'
+                            WHEN > 100 THEN 'big'
+                            WHEN BETWEEN 1 AND 10 THEN 'small'
+                            WHEN IS NULL THEN 'unknown'
+                            ELSE 'other'
+                       END
+                FROM UNNEST(ARRAY[0, 5, 50, 500, NULL]) t(a)
+                """))
+                .matches("VALUES (0, 'zero'), (5, 'small'), (50, 'other'), (500, 'big'), (NULL, 'unknown')");
+
+        assertThat(assertions.query(
+                """
+                SELECT a
+                FROM UNNEST(ARRAY[5, NULL, 50]) t(a)
+                WHERE CASE a WHEN BETWEEN 1 AND 10 THEN true ELSE false END
+                """))
+                .matches("VALUES 5");
+
+        assertThat(assertions.query(
+                """
+                SELECT a,
+                       CASE a WHEN BETWEEN 1 AND 10 THEN 1 ELSE 0 END,
+                       CASE a WHEN NOT BETWEEN 1 AND 10 THEN 1 ELSE 0 END,
+                       CASE a WHEN BETWEEN SYMMETRIC 10 AND 1 THEN 1 ELSE 0 END,
+                       -- IN (1, 2) becomes a range check like BETWEEN, while IN (5, 50) stays an IN predicate.
+                       CASE a WHEN IN (1, 2) THEN 1 ELSE 0 END,
+                       CASE a WHEN NOT IN (1, 2) THEN 1 ELSE 0 END,
+                       CASE a WHEN IN (5, 50) THEN 1 ELSE 0 END,
+                       CASE a WHEN IS DISTINCT FROM 5 THEN 1 ELSE 0 END
+                FROM UNNEST(ARRAY[1, 5, 50, NULL]) t(a)
+                """))
+                .matches(
+                        """
+                        VALUES
+                            (1, 1, 0, 1, 1, 0, 0, 1),
+                            (5, 1, 0, 1, 0, 1, 1, 0),
+                            (50, 0, 1, 0, 0, 1, 1, 1),
+                            (NULL, 0, 0, 0, 0, 0, 0, 1)
+                        """);
+    }
+
+    @Test
+    public void testNullOperandOfObjectType()
+    {
+        assertThat(assertions.query(
+                """
+                SELECT s,
+                       CASE s WHEN BETWEEN 'a' AND 'b' THEN 1 ELSE 0 END,
+                       CASE s WHEN NOT BETWEEN 'a' AND 'b' THEN 1 ELSE 0 END,
+                       CASE s WHEN LIKE 'a%' THEN 1 WHEN IS NULL THEN 2 ELSE 0 END
+                FROM UNNEST(ARRAY[VARCHAR 'abc', NULL, 'xyz']) t(s)
+                """))
+                .matches("VALUES (VARCHAR 'abc', 1, 0, 1), (NULL, 0, 0, 2), ('xyz', 0, 1, 0)");
+
+        assertThat(assertions.query(
+                """
+                SELECT d, CASE d WHEN BETWEEN 1 AND 10 THEN 1 ELSE 0 END
+                FROM UNNEST(ARRAY[DECIMAL '5.0000000000000000000000000000', NULL]) t(d)
+                """))
+                .matches("VALUES (DECIMAL '5.0000000000000000000000000000', 1), (NULL, 0)");
+    }
+
+    @Test
+    public void testNullInPredicate()
+    {
+        // The predicate can be unknown for a non-null operand, too
+        assertThat(assertions.query(
+                """
+                SELECT a, b,
+                       CASE a WHEN >= b THEN 1 ELSE 0 END,
+                       CASE a WHEN BETWEEN 1 AND b THEN 1 ELSE 0 END,
+                       CASE a WHEN NOT BETWEEN 10 AND b THEN 1 ELSE 0 END,
+                       CASE a WHEN BETWEEN SYMMETRIC 1 AND b THEN 1 ELSE 0 END,
+                       CASE a WHEN IN (1, b) THEN 1 ELSE 0 END
+                FROM (VALUES (1, 10), (10, 10), (1, NULL), (5, NULL), (NULL, 10), (NULL, -1), (NULL, NULL)) t(a, b)
+                -- Keep the projection from merging into VALUES so it runs as compiled code, not in the interpreter.
+                WHERE rand() >= 0
+                """))
+                .matches(
+                        """
+                        VALUES
+                            (1, 10, 0, 1, 1, 1, 1),
+                            (10, 10, 1, 1, 0, 1, 1),
+                            (1, NULL, 0, 0, 1, 0, 1),
+                            (5, NULL, 0, 0, 1, 0, 0),
+                            (NULL, 10, 0, 0, 0, 0, 0),
+                            (NULL, -1, 0, 0, 0, 0, 0),
+                            (NULL, NULL, 0, 0, 0, 0, 0)
+                        """);
+    }
+
+    @Test
+    public void testNullOperandInNestedCase()
+    {
+        assertThat(assertions.query(
+                """
+                SELECT a, b,
+                       CASE a
+                            WHEN BETWEEN 1 AND CASE b WHEN BETWEEN 1 AND 10 THEN 1 WHEN IS NULL THEN 10 END THEN 1
+                            WHEN IS NULL THEN CASE b WHEN BETWEEN 1 AND 10 THEN 2 ELSE 3 END
+                            ELSE 4
+         
```

---

### Incident Patch 2: `ef4b5f50` (2026-12-10)
**Commit Message**: Use smaller side as spatial join build

A spatial join indexes its whole right side in memory, so a large
right side can exhaust the node.

**File**: `core/trino-main/src/main/java/io/trino/sql/planner/iterative/rule/ExtractSpatialJoins.java` (modified, +57/-20)
```diff
@@ -80,6 +80,7 @@
 import static com.google.common.collect.ImmutableList.toImmutableList;
 import static io.airlift.concurrent.MoreFutures.getFutureValue;
 import static io.trino.SystemSessionProperties.getCharVarcharCoercion;
+import static io.trino.SystemSessionProperties.getJoinDistributionType;
 import static io.trino.SystemSessionProperties.getSpatialPartitioningTableName;
 import static io.trino.SystemSessionProperties.isSpatialJoinEnabled;
 import static io.trino.matching.Capture.newCapture;
@@ -92,6 +93,7 @@
 import static io.trino.sql.ir.IrExpressions.comparison;
 import static io.trino.sql.ir.IrExpressions.matchComparison;
 import static io.trino.sql.planner.ExpressionNodeInliner.replaceExpression;
+import static io.trino.sql.planner.OptimizerConfig.JoinDistributionType.AUTOMATIC;
 import static io.trino.sql.planner.SymbolsExtractor.extractUnique;
 import static io.trino.sql.planner.plan.JoinType.INNER;
 import static io.trino.sql.planner.plan.JoinType.LEFT;
@@ -126,7 +128,11 @@
  * <p>
  * - arguments of the spatial function are non-scalar expressions;
  * - one of the arguments uses symbols from left side of the join, the other from right;
- * - radius is either scalar expression or uses symbols only from the right (build) side of the join.
+ * - radius is either scalar expression or uses symbols only from the build side of the join.
+ * <p>
+ * For inner joins with AUTOMATIC {@code join_distribution_type}, the smaller estimated input
+ * is preferred as the build side when that orientation is eligible. The criteria above apply
+ * to the chosen orientation.
  * <p>
  * For inner join, replaces cross join node and a qualifying filter on top with a single
  * spatial join node.
@@ -156,6 +162,8 @@ public class ExtractSpatialJoins
     private static final TypeDescriptor GEOMETRY_TYPE_SIGNATURE = new TypeDescriptor("Geometry");
     private static final TypeDescriptor SPHERICAL_GEOGRAPHY_TYPE_SIGNATURE = new TypeDescriptor("SphericalGeography");
     private static final String KDB_TREE_TYPENAME = "KdbTree";
+    // Minimum ratio of right to left estimated size that flips an inner join
+    private static final double BUILD_SIDE_SIZE_RATIO = 2;
 
     private final PlannerContext plannerContext;
     private final SplitManager splitManager;
@@ -212,23 +220,54 @@ public Result apply(FilterNode node, Captures captures, Context context)
             JoinNode joinNode = captures.get(JOIN);
             Expression filter = node.getPredicate();
             List<Call> spatialFunctions = extractSupportedSpatialFunctions(filter);
-            for (Call spatialFunction : spatialFunctions) {
-                Result result = tryCreateSpatialJoin(context, joinNode, filter, node.getId(), node.getOutputSymbols(), spatialFunction, Optional.empty(), plannerContext, splitManager, pageSourceManager);
-                if (!result.isEmpty()) {
-                    return result;
+            List<Call> spatialComparisons = extractSupportedSpatialComparisons(filter);
+            if (spatialFunctions.isEmpty() && spatialComparisons.isEmpty()) {
+                return Result.empty();
+            }
+
+            // The right side becomes the build side. When it is much larger, try the flipped join first.
+            List<JoinNode> orientations = ImmutableList.of(joinNode);
+            if (getJoinDistributionType(context.getSession()) == AUTOMATIC) {
+                JoinNode flippedJoin = joinNode.flipChildren();
+                if (shouldPreferFlippedJoin(joinNode, context)) {
+                    orientations = ImmutableList.of(flippedJoin, joinNode);
+                }
+                else {
+                    orientations = ImmutableList.of(joinNode, flippedJoin);
                 }
             }
 
-            List<Call> spatialComparisons = extractSupportedSpatialComparisons(filter);
-            for (Call spatialComparison : spatialComparisons) {
-                Result result = tryCreateSpatialJoin(context, joinNode, filter, node.getId(), node.getOutputSymbols(), spatialComparison, plannerContext, splitManager, pageSourceManager);
-                if (!result.isEmpty()) {
-                    return result;
+            for (JoinNode orientedJoin : orientations) {
+                for (Call spatialFunction : spatialFunctions) {
+                    Result result = tryCreateSpatialJoin(context, orientedJoin, filter, node.getId(), spatialFunction, Optional.empty(), plannerContext, splitManager, pageSourceManager);
+                    if (!result.isEmpty()) {
+                        return result;
+                    }
+                }
+
+                for (Call spatialComparison : spatialComparisons) {
+                    Result result = tryCreateSpatialJoin(context, orientedJoin, filter, node.getId(), spatialComparison, plannerContext, splitManager, pageSourceManager);
+                    if (!result.isEmpty()) {
+                        return result;
+                    }
                 }

```

**File**: `plugin/trino-geospatial/src/test/java/io/trino/plugin/geospatial/TestExtractSpatialInnerJoin.java` (modified, +217/-0)
```diff
@@ -15,19 +15,23 @@
 
 import com.google.common.collect.ImmutableList;
 import com.google.common.collect.ImmutableMap;
+import io.trino.cost.PlanNodeStatsEstimate;
 import io.trino.metadata.ResolvedFunction;
 import io.trino.metadata.TestingFunctionResolution;
 import io.trino.sql.ir.Call;
 import io.trino.sql.ir.Constant;
 import io.trino.sql.ir.Logical;
 import io.trino.sql.ir.Reference;
 import io.trino.sql.planner.Symbol;
+import io.trino.sql.planner.assertions.PlanMatchPattern;
 import io.trino.sql.planner.iterative.rule.ExtractSpatialJoins.ExtractSpatialInnerJoin;
 import io.trino.sql.planner.iterative.rule.test.RuleBuilder;
 import io.trino.sql.planner.iterative.rule.test.RuleTester;
+import io.trino.sql.planner.plan.PlanNodeId;
 import org.junit.jupiter.api.Test;
 
 import static io.trino.SessionTestUtils.TEST_SESSION;
+import static io.trino.SystemSessionProperties.JOIN_DISTRIBUTION_TYPE;
 import static io.trino.SystemSessionProperties.getCharVarcharCoercion;
 import static io.trino.plugin.geospatial.GeometryType.GEOMETRY;
 import static io.trino.plugin.geospatial.SphericalGeographyType.SPHERICAL_GEOGRAPHY;
@@ -37,10 +41,12 @@
 import static io.trino.sql.analyzer.TypeDescriptorProvider.fromTypes;
 import static io.trino.sql.ir.ComparisonOperator.GREATER_THAN;
 import static io.trino.sql.ir.ComparisonOperator.LESS_THAN;
+import static io.trino.sql.ir.ComparisonOperator.LESS_THAN_OR_EQUAL;
 import static io.trino.sql.ir.ComparisonOperator.NOT_EQUAL;
 import static io.trino.sql.ir.IrExpressions.not;
 import static io.trino.sql.ir.Logical.Operator.AND;
 import static io.trino.sql.ir.TestingIr.comparison;
+import static io.trino.sql.planner.OptimizerConfig.JoinDistributionType.BROADCAST;
 import static io.trino.sql.planner.assertions.PlanMatchPattern.expression;
 import static io.trino.sql.planner.assertions.PlanMatchPattern.project;
 import static io.trino.sql.planner.assertions.PlanMatchPattern.spatialJoin;
@@ -52,6 +58,7 @@ public class TestExtractSpatialInnerJoin
 {
     private static final TestingFunctionResolution FUNCTIONS = new TestingFunctionResolution(new GeoPlugin());
     private static final ResolvedFunction ST_CONTAINS = FUNCTIONS.resolveFunction("st_contains", fromTypes(GEOMETRY, GEOMETRY));
+    private static final ResolvedFunction ST_DISTANCE = FUNCTIONS.resolveFunction("st_distance", fromTypes(GEOMETRY, GEOMETRY));
     private static final ResolvedFunction ST_POINT = FUNCTIONS.resolveFunction("st_point", fromTypes(DOUBLE, DOUBLE));
     private static final ResolvedFunction ST_GEOMETRY_FROM_TEXT = FUNCTIONS.resolveFunction("st_geometryfromtext", fromTypes(VARCHAR));
 
@@ -361,6 +368,216 @@ public void testPushDownAnd()
                                 values(ImmutableMap.of("geometry1", 0, "geometry2", 1))));
     }
 
+    @Test
+    public void testLargerRightSideBecomesProbe()
+    {
+        assertContainsJoin(
+                assertRuleApplication()
+                        .overrideStats("left", rowCount(10))
+                        .overrideStats("right", rowCount(1000)),
+                true);
+    }
+
+    @Test
+    public void testKeepsOrderWithoutSizeEstimate()
+    {
+        assertContainsJoin(
+                assertRuleApplication()
+                        .overrideStats("left", PlanNodeStatsEstimate.unknown())
+                        .overrideStats("right", rowCount(1000)),
+                false);
+    }
+
+    @Test
+    public void testKeepsOrderWithoutAutomaticJoinDistribution()
+    {
+        assertContainsJoin(
+                assertRuleApplication()
+                        .setSystemProperty(JOIN_DISTRIBUTION_TYPE, BROADCAST.name())
+                        .overrideStats("left", rowCount(10))
+                        .overrideStats("right", rowCount(1000)),
+                false);
+    }
+
+    @Test
+    public void testKeepsOrderWhenRightSideIsLessThanTwiceAsLarge()
+    {
+        assertContainsJoin(
+                assertRuleApplication()
+                        .overrideStats("left", rowCount(1000))
+                        .overrideStats("right", rowCount(1500)),
+                false);
+    }
+
+    @Test
+    public void testFlipsWhenOnlyFlippedJoinIsEligible()
+    {
+        assertRuleApplication()
+                .on(p -> {
+                    Symbol a = p.symbol("a", GEOMETRY);
+                    Symbol b = p.symbol("b", GEOMETRY);
+                    Symbol radius = p.symbol("radius", DOUBLE);
+                    return p.filter(
+                            comparison(LESS_THAN_OR_EQUAL, distanceCall(a.toSymbolReference(), b.toSymbolReference()), radius.toSymbolReference()),
+                            p.join(INNER,
+                                    p.values(new PlanNodeId("left"), a, radius),
+                                    p.values(new PlanNodeId("right"), b)));
+                })
+                .matches(
+                        spatialJoin(
+                                comparison(LESS_THAN_OR_EQUAL, new Call
```

**File**: `plugin/trino-geospatial/src/test/java/io/trino/plugin/geospatial/TestSpatialJoinPlanning.java` (modified, +6/-1)
```diff
@@ -49,6 +49,7 @@
 import static com.google.common.base.Preconditions.checkArgument;
 import static com.google.common.base.Strings.nullToEmpty;
 import static io.trino.SessionTestUtils.TEST_SESSION;
+import static io.trino.SystemSessionProperties.JOIN_DISTRIBUTION_TYPE;
 import static io.trino.SystemSessionProperties.SPATIAL_PARTITIONING_TABLE_NAME;
 import static io.trino.SystemSessionProperties.getCharVarcharCoercion;
 import static io.trino.geospatial.KdbTree.Node.newLeaf;
@@ -67,6 +68,7 @@
 import static io.trino.sql.ir.IrExpressions.not;
 import static io.trino.sql.ir.Logical.Operator.AND;
 import static io.trino.sql.ir.TestingIr.comparison;
+import static io.trino.sql.planner.OptimizerConfig.JoinDistributionType.PARTITIONED;
 import static io.trino.sql.planner.assertions.PlanMatchPattern.any;
 import static io.trino.sql.planner.assertions.PlanMatchPattern.anyTree;
 import static io.trino.sql.planner.assertions.PlanMatchPattern.exchange;
@@ -494,7 +496,10 @@ public void testDistributedSpatialJoinOverUnion()
                 "SELECT a.name, b.name " +
                         "FROM (SELECT name FROM tpch.tiny.region UNION ALL SELECT name FROM tpch.tiny.nation) a, tpch.tiny.customer b " +
                         "WHERE ST_Contains(ST_GeometryFromText(a.name), ST_GeometryFromText(b.name))",
-                withSpatialPartitioning("kdb_tree"),
+                // Non-automatic join distribution keeps the written order, so the union stays on the probe side
+                Session.builder(withSpatialPartitioning("kdb_tree"))
+                        .setSystemProperty(JOIN_DISTRIBUTION_TYPE, PARTITIONED.name())
+                        .build(),
                 anyTree(
                         spatialJoin(new Call(ST_CONTAINS, ImmutableList.of(new Reference(GEOMETRY, "g1"), new Reference(GEOMETRY, "g3"))),
                                 Optional.of(KDB_TREE_JSON),
```

**File**: `plugin/trino-geospatial/src/test/java/io/trino/plugin/geospatial/TestSpatialJoins.java` (modified, +53/-0)
```diff
@@ -14,14 +14,24 @@
 package io.trino.plugin.geospatial;
 
 import io.trino.Session;
+import io.trino.plugin.hive.HiveTableHandle;
 import io.trino.plugin.hive.TestingHivePlugin;
+import io.trino.sql.planner.Plan;
+import io.trino.sql.planner.plan.SpatialJoinNode;
+import io.trino.sql.planner.plan.TableScanNode;
 import io.trino.sql.query.QueryAssertions;
 import io.trino.testing.AbstractTestQueryFramework;
 import io.trino.testing.DistributedQueryRunner;
 import io.trino.testing.QueryRunner;
 import org.junit.jupiter.api.Test;
 
+import java.util.List;
+
+import static com.google.common.collect.ImmutableList.toImmutableList;
+import static io.trino.SystemSessionProperties.JOIN_DISTRIBUTION_TYPE;
 import static io.trino.SystemSessionProperties.SPATIAL_PARTITIONING_TABLE_NAME;
+import static io.trino.sql.planner.OptimizerConfig.JoinDistributionType.AUTOMATIC;
+import static io.trino.sql.planner.optimizations.PlanNodeSearcher.searchFrom;
 import static io.trino.testing.TestingSession.testSessionBuilder;
 import static java.lang.String.format;
 import static org.assertj.core.api.Assertions.assertThat;
@@ -96,6 +106,49 @@ public void testDistributedSpatialJoinContains()
         testSpatialJoinContains(session);
     }
 
+    @Test
+    public void testSpatialJoinWithLargerRightSide()
+    {
+        assertUpdate("CREATE TABLE larger_right_points AS SELECT * FROM (" + POINTS_SQL + ") AS t (latitude, longitude, name, id)", 4);
+        assertUpdate("CREATE TABLE larger_right_polygons AS SELECT * FROM (" + POLYGONS_SQL + ") AS t (wkt, name, id)", 6);
+
+        Session session = Session.builder(getSession())
+                .setSystemProperty(JOIN_DISTRIBUTION_TYPE, AUTOMATIC.name())
+                .build();
+
+        assertQuery(
+                session,
+                "SELECT b.name, a.name " +
+                        "FROM larger_right_points a, larger_right_polygons b " +
+                        "WHERE ST_Contains(ST_GeometryFromText(wkt), ST_Point(longitude, latitude))",
+                "VALUES ('a', 'x'), ('b', 'y'), ('c', 'y'), ('d', 'z')",
+                plan -> assertBuildSideTable(plan, "larger_right_points"));
+
+        assertQuery(
+                session,
+                "SELECT a.name, b.id, a.id, b.name " +
+                        "FROM larger_right_points a JOIN larger_right_polygons b " +
+                        "ON ST_Within(ST_Point(longitude, latitude), ST_GeometryFromText(wkt))",
+                "VALUES ('x', 1, 1, 'a'), ('y', 2, 2, 'b'), ('y', 3, 2, 'c'), ('z', 4, 3, 'd')",
+                plan -> assertBuildSideTable(plan, "larger_right_points"));
+
+        assertUpdate("DROP TABLE larger_right_points");
+        assertUpdate("DROP TABLE larger_right_polygons");
+    }
+
+    private static void assertBuildSideTable(Plan plan, String tableName)
+    {
+        SpatialJoinNode join = (SpatialJoinNode) searchFrom(plan.getRoot())
+                .where(SpatialJoinNode.class::isInstance)
+                .findOnlyElement();
+        List<String> buildTables = searchFrom(join.getRight())
+                .where(TableScanNode.class::isInstance)
+                .findAll().stream()
+                .map(node -> ((HiveTableHandle) ((TableScanNode) node).getTable().connectorHandle()).getTableName())
+                .collect(toImmutableList());
+        assertThat(buildTables).containsExactly(tableName);
+    }
+
     private void testSpatialJoinContains(Session session)
     {
         // Test ST_Contains(build, probe)
```

#### Recent Merged Pull Requests:
- **PR #32698** (2026-12-12): Bump com.azure:azure-core-tracing-opentelemetry from 1.0.0-beta.68 to 1.0.0-beta.69 (@dependabot[bot])
- **PR #32693** (2026-12-12): Update bytecode to 1.9 (@wendigo)
- **PR #32688** (2026-12-11): Remove racy dynamic filter asserts in short-circuit test (@findepi)
- **PR #32679** (2026-12-11): Use offset-based Variant decoding in VariantUtil (@wendigo)
- **PR #32677** (closed): Wait for dynamic filter in join short-circuit test (@wendigo)
- **PR #32676** (2026-12-11): Add Parquet writer dictionary page size config (@wendigo)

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
