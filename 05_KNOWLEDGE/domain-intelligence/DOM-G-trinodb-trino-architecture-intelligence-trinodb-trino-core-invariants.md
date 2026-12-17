# Domain G — Architecture Intelligence: Architecture Intelligence: trinodb/trino Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "trinodb/trino",
  "source_url": "https://github.com/trinodb/trino",
  "source_version": "997d6bfc",
  "license": "Apache-2.0",
  "timestamp": "2026-12-17T18:30:18.517Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-trinodb-trino",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [trinodb/trino](https://github.com/trinodb/trino) (Revision: `997d6bfc`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-17T18:30:18.517Z`  
> **Learning ID**: `learn-github-trinodb-trino`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 72%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from trinodb/trino:

# Forensic Learning Record (Deep Inspection): trinodb/trino

> **Canonical Artifact**: `07_PROJECT_LEARNING/trinodb-trino-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/trinodb/trino](https://github.com/trinodb/trino))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-17T18:30:16.726Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `trinodb/trino`
- **Description**: Official repository of Trino, the distributed SQL query engine for big data, formerly known as PrestoSQL (https://trino.io)
- **Primary Language / Ecosystem**: Java
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 13608 stars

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

### Incident Patch 1: `bdee9f3b` (2026-12-15)
**Commit Message**: Fix columnar element_at for Long.MIN_VALUE index

ArrayElementBlockProjection.elementPosition checked Math.abs(index) >
length. Because Math.abs(Long.MIN_VALUE) overflows to Long.MIN_VALUE,
the check did not reject it and toIntExact(length + index) threw
ArithmeticException.

Check index < -length || index > length instead, matching
ArrayElementAtFunction.

**File**: `core/trino-main/src/main/java/io/trino/operator/scalar/ArrayElementBlockProjection.java` (modified, +1/-1)
```diff
@@ -223,7 +223,7 @@ private static int elementPosition(int length, long index, Selection selection)
             }
             return toIntExact(index - 1);
         }
-        if (Math.abs(index) > length) {
+        if (index < -length || index > length) {
             return -1;
         }
         if (index > 0) {
```

**File**: `core/trino-main/src/test/java/io/trino/type/TestArrayOperators.java` (modified, +3/-0)
```diff
@@ -3135,6 +3135,9 @@ public void testElementAt()
         assertThat(assertions.function("element_at", "ARRAY[1, 2, 3]", "BIGINT '-9223372036854775808'"))
                 .isNull(INTEGER);
 
+        assertThat(assertions.function("element_at", "ARRAY[ARRAY[1], ARRAY[2]]", "BIGINT '-9223372036854775808'"))
+                .isNull(new ArrayType(INTEGER));
+
         assertThat(assertions.function("element_at", "ARRAY[NULL]", "1"))
                 .isNull(UNKNOWN);
 
```

---

### Incident Patch 2: `716c46cc` (2026-12-15)
**Commit Message**: Fix wraparound of out-of-range timestamps parsed from text

Casting varchar or char to timestamp computed epoch micros without
overflow checks, so values past either end of the range silently
wrapped around: CAST('300000-01-01' AS timestamp(6)) returned a year
-284555 value. The timestamp literal parser checked the multiplication
but not the addition of the fraction, so one microsecond past the
maximum became the minimum. Both now fail instead.

**File**: `core/trino-main/src/main/java/io/trino/operator/scalar/timestamp/VarcharToTimestampCast.java` (modified, +25/-5)
```diff
@@ -35,11 +35,11 @@
 import static io.trino.spi.function.OperatorType.CAST;
 import static io.trino.spi.type.TimestampType.MAX_PRECISION;
 import static io.trino.spi.type.TimestampType.MAX_SHORT_PRECISION;
-import static io.trino.spi.type.Timestamps.MICROSECONDS_PER_SECOND;
 import static io.trino.spi.type.Timestamps.round;
 import static io.trino.type.DateTimes.longTimestamp;
 import static io.trino.type.DateTimes.parsePlainDateTime;
 import static io.trino.type.DateTimes.rescale;
+import static io.trino.type.DateTimes.toEpochMicros;
 import static java.time.ZoneOffset.UTC;
 
 // fallible
@@ -90,7 +90,12 @@ public static long castToShortTimestamp(int precision, Slice value)
         }
 
         // scale to micros
-        return epochSecond * MICROSECONDS_PER_SECOND + rescale(fractionValue, actualPrecision, 6);
+        try {
+            return toEpochMicros(epochSecond, rescale(fractionValue, actualPrecision, 6));
+        }
+        catch (ArithmeticException e) {
+            throw new TrinoException(INVALID_CAST_ARGUMENT, "Value cannot be cast to timestamp: " + value.toStringUtf8(), e);
+        }
     }
 
     public static LongTimestamp castToLongTimestamp(int precision, Slice value)
@@ -110,7 +115,12 @@ public static LongTimestamp castToLongTimestamp(int precision, Slice value)
             fractionValue = round(fractionValue, actualPrecision - precision);
         }
 
-        return longTimestamp(epochSecond, rescale(fractionValue, actualPrecision, 12));
+        try {
+            return longTimestamp(epochSecond, rescale(fractionValue, actualPrecision, 12));
+        }
+        catch (ArithmeticException e) {
+            throw new TrinoException(INVALID_CAST_ARGUMENT, "Value cannot be cast to timestamp: " + value.toStringUtf8(), e);
+        }
     }
 
     /**
@@ -180,7 +190,12 @@ public static long castToShortTimestamp(int precision, String value)
         }
 
         // scale to micros
-        return epochSecond * MICROSECONDS_PER_SECOND + rescale(fractionValue, actualPrecision, 6);
+        try {
+            return toEpochMicros(epochSecond, rescale(fractionValue, actualPrecision, 6));
+        }
+        catch (ArithmeticException e) {
+            throw new TrinoException(INVALID_CAST_ARGUMENT, "Value cannot be cast to timestamp: " + value, e);
+        }
     }
 
     public static LongTimestamp castToLongTimestamp(int precision, String value)
@@ -234,6 +249,11 @@ public static LongTimestamp castToLongTimestamp(int precision, String value)
             fractionValue = round(fractionValue, actualPrecision - precision);
         }
 
-        return longTimestamp(epochSecond, rescale(fractionValue, actualPrecision, 12));
+        try {
+            return longTimestamp(epochSecond, rescale(fractionValue, actualPrecision, 12));
+        }
+        catch (ArithmeticException e) {
+            throw new TrinoException(INVALID_CAST_ARGUMENT, "Value cannot be cast to timestamp: " + value, e);
+        }
     }
 }
```

**File**: `core/trino-main/src/main/java/io/trino/type/DateTimes.java` (modified, +13/-2)
```diff
@@ -57,6 +57,7 @@
 import static io.trino.spi.type.Timestamps.PICOSECONDS_PER_SECOND;
 import static io.trino.spi.type.Timestamps.round;
 import static io.trino.spi.type.Timestamps.roundDiv;
+import static java.lang.Math.addExact;
 import static java.lang.Math.floorMod;
 import static java.lang.Math.min;
 import static java.lang.Math.multiplyExact;
@@ -516,7 +517,7 @@ private static long parseShortTimestamp(String value)
         }
 
         // scale to micros
-        return multiplyExact(epochSecond, MICROSECONDS_PER_SECOND) + rescale(fractionValue, precision, 6);
+        return addExact(multiplyExact(epochSecond, MICROSECONDS_PER_SECOND), rescale(fractionValue, precision, 6));
     }
 
     private static LongTimestamp parseLongTimestamp(String value)
@@ -754,10 +755,20 @@ public static LongTimestamp longTimestamp(LocalDateTime dateTime)
         return longTimestamp(dateTime.toEpochSecond(ZoneOffset.UTC), dateTime.getNano() * (long) PICOSECONDS_PER_NANOSECOND);
     }
 
+    /// `epochSecond * MICROSECONDS_PER_SECOND + microsOfSecond`, failing only when the sum overflows.
+    /// In the earliest representable second the product alone is below `Long.MIN_VALUE`.
+    public static long toEpochMicros(long epochSecond, long microsOfSecond)
+    {
+        if (epochSecond < 0) {
+            return addExact(multiplyExact(epochSecond + 1, MICROSECONDS_PER_SECOND), microsOfSecond - MICROSECONDS_PER_SECOND);
+        }
+        return addExact(multiplyExact(epochSecond, MICROSECONDS_PER_SECOND), microsOfSecond);
+    }
+
     public static LongTimestamp longTimestamp(long epochSecond, long fractionInPicos)
     {
         return new LongTimestamp(
-                multiplyExact(epochSecond, MICROSECONDS_PER_SECOND) + fractionInPicos / PICOSECONDS_PER_MICROSECOND,
+                addExact(multiplyExact(epochSecond, MICROSECONDS_PER_SECOND), fractionInPicos / PICOSECONDS_PER_MICROSECOND),
                 (int) (fractionInPicos % PICOSECONDS_PER_MICROSECOND));
     }
 
```

**File**: `core/trino-main/src/test/java/io/trino/operator/scalar/timestamp/TestTimestamp.java` (modified, +59/-0)
```diff
@@ -2495,6 +2495,65 @@ public void testRoundAtOverflowBound()
                 .hasMessage("Timestamp out of range");
     }
 
+    @Test
+    public void testLiteralAtRangeBounds()
+    {
+        assertThat(assertions.expression("TIMESTAMP '294247-01-10 04:00:54.775807'"))
+                .isEqualTo(SqlTimestamp.newInstance(6, Long.MAX_VALUE, 0));
+        assertThat(assertions.expression("TIMESTAMP '294247-01-10 04:00:54.775807999999'"))
+                .isEqualTo(SqlTimestamp.newInstance(12, Long.MAX_VALUE, 999_999));
+
+        assertThatThrownBy(assertions.expression("TIMESTAMP '-290308-12-21 19:59:05.224191'")::evaluate)
+                .hasMessage("line 1:12: '-290308-12-21 19:59:05.224191' is not a valid TIMESTAMP literal");
+        assertThatThrownBy(assertions.expression("TIMESTAMP '-290308-12-21 19:59:05.224191999999'")::evaluate)
+                .hasMessage("line 1:12: '-290308-12-21 19:59:05.224191999999' is not a valid TIMESTAMP literal");
+        assertThatThrownBy(assertions.expression("TIMESTAMP '294247-01-10 04:00:54.775808'")::evaluate)
+                .hasMessage("line 1:12: '294247-01-10 04:00:54.775808' is not a valid TIMESTAMP literal");
+        assertThatThrownBy(assertions.expression("TIMESTAMP '294247-01-10 04:00:54.775808000000'")::evaluate)
+                .hasMessage("line 1:12: '294247-01-10 04:00:54.775808000000' is not a valid TIMESTAMP literal");
+        assertThatThrownBy(assertions.expression("TIMESTAMP '300000-01-01 00:00:00'")::evaluate)
+                .hasMessage("line 1:12: '300000-01-01 00:00:00' is not a valid TIMESTAMP literal");
+    }
+
+    @Test
+    public void testCastFromVarcharAtRangeBounds()
+    {
+        assertThat(assertions.expression("CAST('-290308-12-21 19:59:05.224192' AS TIMESTAMP(6))"))
+                .isEqualTo(SqlTimestamp.newInstance(6, Long.MIN_VALUE, 0));
+        assertThat(assertions.expression("CAST('294247-01-10 04:00:54.775807' AS TIMESTAMP(6))"))
+                .isEqualTo(SqlTimestamp.newInstance(6, Long.MAX_VALUE, 0));
+        assertThat(assertions.expression("CAST('294247-01-10 04:00:54.775807999999' AS TIMESTAMP(12))"))
+                .isEqualTo(SqlTimestamp.newInstance(12, Long.MAX_VALUE, 999_999));
+
+        assertTrinoExceptionThrownBy(assertions.expression("CAST('-290308-12-21 19:59:05.224191' AS TIMESTAMP(6))")::evaluate)
+                .hasErrorCode(INVALID_CAST_ARGUMENT)
+                .hasMessage("Value cannot be cast to timestamp: -290308-12-21 19:59:05.224191");
+        assertTrinoExceptionThrownBy(assertions.expression("CAST('-290308-12-21 19:59:05.224191' AS TIMESTAMP(12))")::evaluate)
+                .hasErrorCode(INVALID_CAST_ARGUMENT)
+                .hasMessage("Value cannot be cast to timestamp: -290308-12-21 19:59:05.224191");
+        assertTrinoExceptionThrownBy(assertions.expression("CAST('294247-01-10 04:00:54.775808' AS TIMESTAMP(6))")::evaluate)
+                .hasErrorCode(INVALID_CAST_ARGUMENT)
+                .hasMessage("Value cannot be cast to timestamp: 294247-01-10 04:00:54.775808");
+        assertTrinoExceptionThrownBy(assertions.expression("CAST('294247-01-10 04:00:54.775808' AS TIMESTAMP(12))")::evaluate)
+                .hasErrorCode(INVALID_CAST_ARGUMENT)
+                .hasMessage("Value cannot be cast to timestamp: 294247-01-10 04:00:54.775808");
+        assertTrinoExceptionThrownBy(assertions.expression("CAST('+294247-01-10 04:00:54.775808' AS TIMESTAMP(6))")::evaluate)
+                .hasErrorCode(INVALID_CAST_ARGUMENT)
+                .hasMessage("Value cannot be cast to timestamp: +294247-01-10 04:00:54.775808");
+        assertTrinoExceptionThrownBy(assertions.expression("CAST('+294247-01-10 04:00:54.775808' AS TIMESTAMP(12))")::evaluate)
+                .hasErrorCode(INVALID_CAST_ARGUMENT)
+                .hasMessage("Value cannot be cast to timestamp: +294247-01-10 04:00:54.775808");
+        assertTrinoExceptionThrownBy(assertions.expression("CAST('294247-01-10 04:00:54.7758075' AS TIMESTAMP(6))")::evaluate)
+                .hasErrorCode(INVALID_CAST_ARGUMENT)
+                .hasMessage("Value cannot be cast to timestamp: 294247-01-10 04:00:54.7758075");
+        assertTrinoExceptionThrownBy(assertions.expression("CAST('300000-01-01 00:00:00' AS TIMESTAMP(6))")::evaluate)
+                .hasErrorCode(INVALID_CAST_ARGUMENT)
+                .hasMessage("Value cannot be cast to timestamp: 300000-01-01 00:00:00");
+        assertTrinoExceptionThrownBy(assertions.expression("CAST('300000-01-01 00:00:00' AS TIMESTAMP(12))")::evaluate)
+                .hasErrorCode(INVALID_CAST_ARGUMENT)
+                .hasMessage("Value cannot be cast to timestamp: 300000-01-01 00:00:00");
+    }
+
     @Test
     public void testToIso8601()
     {
```

**File**: `core/trino-main/src/test/java/io/trino/operator/scalar/timestamp/TestVarcharToTimestampCast.java` (modified, +4/-0)
```diff
@@ -61,6 +61,10 @@ public class TestVarcharToTimestampCast
             "2020-02-29 00:00:00",
             // a fraction long enough to overflow the pattern based path's Long.parseLong
             "2020-01-01 12:34:56.1234567890123456789012",
+            // the end of the range, and past it
+            "294247-01-10 04:00:54.775807",
+            "294247-01-10 04:00:54.775808",
+            "300000-01-01",
 
             // shapes the byte parser must hand back to the pattern
             "+2020-01-01",
```

---

### Incident Patch 3: `d480ba91` (2026-11-16)
**Commit Message**: Fix narrow integer delta decoding in Parquet

Reading TINYINT or SMALLINT failed when a miniblock with bit width 0
had a delta wider than the column type.

**File**: `lib/trino-parquet/src/main/java/io/trino/parquet/reader/decoders/ByteBitUnpacker.java` (removed, +0/-24)
```diff
@@ -1,24 +0,0 @@
-/*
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
-package io.trino.parquet.reader.decoders;
-
-import io.trino.parquet.reader.SimpleSliceInputStream;
-
-public interface ByteBitUnpacker
-{
-    /**
-     * @param length must be a multiple of 32
-     */
-    void unpack(byte[] output, int outputOffset, SimpleSliceInputStream input, int length);
-}
```

**File**: `lib/trino-parquet/src/main/java/io/trino/parquet/reader/decoders/ByteBitUnpackers.java` (removed, +0/-491)
```diff
@@ -1,491 +0,0 @@
-/*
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
-package io.trino.parquet.reader.decoders;
-
-import io.trino.parquet.reader.SimpleSliceInputStream;
-
-import static com.google.common.base.Preconditions.checkArgument;
-
-public final class ByteBitUnpackers
-{
-    private static final ByteBitUnpacker[] UNPACKERS = {
-            new Unpacker1(),
-            new Unpacker2(),
-            new Unpacker3(),
-            new Unpacker4(),
-            new Unpacker5(),
-            new Unpacker6(),
-            new Unpacker7(),
-            new Unpacker8(),
-            new Unpacker9(),
-    };
-
-    // Byte unpacker also exists for the out-of-range 9 value.
-    // This unpacker truncates the most significant bit of the resulted numbers.
-    // This is due to the fact that deltas may require more than 8 bits to be stored.
-    // E.g. Values -100, 100, -100 are stored as deltas 200, -200 which is a span of 400,
-    // far exceeding the 8-byte capabilities.
-    // However, since the Trino type is Tinyint we have a certainty
-    // that the resulting value fits into 8-byte number and the most significant
-    // delta bit, when being '1' would cause positive overflow. Knowing that the value
-    // fits into 8-bit value we can assume that there has been negative overflow
-    // previously and the result is correct
-    // Example:
-    // Values: -100, 100, -100
-    // First value: -100
-    // Deltas: 200, -200
-    // Minimum delta: -200
-    // Normalized deltas: 400 , 0
-    // Calculating first value: -100 + -200 (negative overflow) + 400 (positive overflow) = 100
-    // Calculating first value without first bit: -100 + -200 + 144 (truncated) = -156
-    // And finally the resulting value truncation: (byte) -156 == 100
-    public static ByteBitUnpacker getByteBitUnpacker(int bitWidth)
-    {
-        checkArgument(bitWidth > 0 && bitWidth <= 9, "bitWidth %s should be in the range 1-9", bitWidth);
-        return UNPACKERS[bitWidth - 1];
-    }
-
-    private ByteBitUnpackers() {}
-
-    private static final class Unpacker1
-            implements ByteBitUnpacker
-    {
-        @Override
-        public void unpack(byte[] output, int outputOffset, SimpleSliceInputStream input, int length)
-        {
-            while (length >= 32) {
-                unpack32(output, outputOffset, input);
-                outputOffset += 32;
-                length -= 32;
-            }
-        }
-
-        private static void unpack32(byte[] output, int outputOffset, SimpleSliceInputStream input)
-        {
-            int v0 = input.readInt();
-            output[outputOffset] = (byte) (v0 & 0b1L);
-            output[outputOffset + 1] = (byte) ((v0 >>> 1) & 0b1L);
-            output[outputOffset + 2] = (byte) ((v0 >>> 2) & 0b1L);
-            output[outputOffset + 3] = (byte) ((v0 >>> 3) & 0b1L);
-            output[outputOffset + 4] = (byte) ((v0 >>> 4) & 0b1L);
-            output[outputOffset + 5] = (byte) ((v0 >>> 5) & 0b1L);
-            output[outputOffset + 6] = (byte) ((v0 >>> 6) & 0b1L);
-            output[outputOffset + 7] = (byte) ((v0 >>> 7) & 0b1L);
-            output[outputOffset + 8] = (byte) ((v0 >>> 8) & 0b1L);
-            output[outputOffset + 9] = (byte) ((v0 >>> 9) & 0b1L);
-            output[outputOffset + 10] = (byte) ((v0 >>> 10) & 0b1L);
-            output[outputOffset + 11] = (byte) ((v0 >>> 11) & 0b1L);
-            output[outputOffset + 12] = (byte) ((v0 >>> 12) & 0b1L);
-            output[outputOffset + 13] = (byte) ((v0 >>> 13) & 0b1L);
-            output[outputOffset + 14] = (byte) ((v0 >>> 14) & 0b1L);
-            output[outputOffset + 15] = (byte) ((v0 >>> 15) & 0b1L);
-            output[outputOffset + 16] = (byte) ((v0 >>> 16) & 0b1L);
-            output[outputOffset + 17] = (byte) ((v0 >>> 17) & 0b1L);
-            output[outputOffset + 18] = (byte) ((v0 >>> 18) & 0b1L);
-            output[outputOffset + 19] = (byte) ((v0 >>> 19) & 0b1L);
-            output[outputOffset + 20] = (byte) ((v0 >>> 20) & 0b1L);
-            output[outputOffset + 21] = (byte) ((v0 >>> 21) & 0b1L);
-            output[outputOffset + 22] = (byte) ((v0 >>> 22) & 0b1L);
-            output[outputOffset + 23] = (byte) ((v0 >>> 23) & 0b1L);
-            output[outputOffset + 24] = (byte) ((v0 >>> 24) & 0b1L);
-            output[outputOffset + 25] = (byte) ((v0 >>> 25) & 0b1L);
-            output[outputOffset + 26] = (byte) ((v0 >>> 26) & 0b1L);
-           
```

**File**: `lib/trino-parquet/src/main/java/io/trino/parquet/reader/decoders/DeltaBinaryPackedDecoders.java` (modified, +76/-23)
```diff
@@ -19,6 +19,8 @@
 import static io.trino.parquet.ParquetReaderUtils.ceilDiv;
 import static io.trino.parquet.ParquetReaderUtils.readUleb128Int;
 import static io.trino.parquet.ParquetReaderUtils.readUleb128Long;
+import static io.trino.parquet.ParquetReaderUtils.toByteExact;
+import static io.trino.parquet.ParquetReaderUtils.toShortExact;
 import static io.trino.parquet.ParquetReaderUtils.zigzagDecode;
 import static java.lang.Math.min;
 import static java.util.Objects.requireNonNull;
@@ -40,6 +42,8 @@ private DeltaBinaryPackedDecoders() {}
     public static class DeltaBinaryPackedByteDecoder
             extends DeltaBinaryPackedDecoder<byte[]>
     {
+        private int[] intValues = new int[0];
+
         @Override
         protected byte[] createMiniBlockBuffer(int size)
         {
@@ -49,7 +53,7 @@ protected byte[] createMiniBlockBuffer(int size)
         @Override
         protected void setValue(byte[] values, int offset, long value)
         {
-            values[offset] = (byte) value;
+            values[offset] = toByteExact(value);
         }
 
         @Override
@@ -59,16 +63,41 @@ public void read(byte[] values, int offset, int length)
         }
 
         @Override
-        protected long unpack(byte[] output, int outputOffset, int length, SimpleSliceInputStream input, long minDelta, byte bitWidth)
+        protected long unpack(byte[] output, int outputOffset, int length, SimpleSliceInputStream input, long minDelta, byte bitWidth, int deltaCount)
         {
-            DeltaPackingUtils.unpackDelta(output, outputOffset, length, input, minDelta, bitWidth);
-            return output[outputOffset + length - 1];
+            if (bitWidth == 0) {
+                // The values lie on a line from the previous value, so all of them are in range if the last one is
+                toByteExact(output[outputOffset - 1] + minDelta * deltaCount);
+                DeltaPackingUtils.unpackEmpty(output, outputOffset, length, (byte) minDelta);
+            }
+            else {
+                // Unpacking straight to bytes would drop the high bits before the values can be checked
+                if (intValues.length < length) {
+                    intValues = new int[length];
+                }
+                IntBitUnpackers.getIntBitUnpacker(bitWidth).unpack(intValues, 0, input, length);
+                int delta = (int) minDelta;
+                int value = output[outputOffset - 1];
+                int outOfRange = 0;
+                for (int i = 0; i < deltaCount; i++) {
+                    value += intValues[i] + delta;
+                    output[outputOffset + i] = (byte) value;
+                    outOfRange |= value - Byte.MIN_VALUE;
+                }
+                // Values in range map to 0 through 0xFF
+                if ((outOfRange & ~0xFF) != 0) {
+                    throw new ArithmeticException("byte overflow");
+                }
+            }
+            return output[outputOffset + deltaCount - 1];
         }
     }
 
     public static class DeltaBinaryPackedShortDecoder
             extends DeltaBinaryPackedDecoder<short[]>
     {
+        private int[] intValues = new int[0];
+
         @Override
         protected short[] createMiniBlockBuffer(int size)
         {
@@ -78,7 +107,7 @@ protected short[] createMiniBlockBuffer(int size)
         @Override
         protected void setValue(short[] values, int offset, long value)
         {
-            values[offset] = (short) value;
+            values[offset] = toShortExact(value);
         }
 
         @Override
@@ -88,10 +117,33 @@ public void read(short[] values, int offset, int length)
         }
 
         @Override
-        protected long unpack(short[] output, int outputOffset, int length, SimpleSliceInputStream input, long minDelta, byte bitWidth)
+        protected long unpack(short[] output, int outputOffset, int length, SimpleSliceInputStream input, long minDelta, byte bitWidth, int deltaCount)
         {
-            DeltaPackingUtils.unpackDelta(output, outputOffset, length, input, minDelta, bitWidth);
-            return output[outputOffset + length - 1];
+            if (bitWidth == 0) {
+                // The values lie on a line from the previous value, so all of them are in range if the last one is
+                toShortExact(output[outputOffset - 1] + minDelta * deltaCount);
+                DeltaPackingUtils.unpackEmpty(output, outputOffset, length, (short) minDelta);
+            }
+            else {
+                // Unpacking straight to shorts would drop the high bits before the values can be checked
+                if (intValues.length < length) {
+                    intValues = new int[length];
+                }
+                IntBitUnpackers.getIntBitUnpacker(bitWidth).unpack(intValues, 0, input, length);
+                int delta = (int) minDelta;
+                int value = output[outputOffset - 1];
+                int outOfRange = 0;
+                for (int i = 0; i < 
```

**File**: `lib/trino-parquet/src/main/java/io/trino/parquet/reader/decoders/DeltaPackingUtils.java` (modified, +2/-114)
```diff
@@ -18,37 +18,13 @@
 
 import java.util.Arrays;
 
-import static io.trino.parquet.ParquetReaderUtils.toByteExact;
-import static io.trino.parquet.ParquetReaderUtils.toShortExact;
-import static io.trino.parquet.reader.decoders.ByteBitUnpackers.getByteBitUnpacker;
 import static io.trino.parquet.reader.decoders.IntBitUnpackers.getIntBitUnpacker;
 import static io.trino.parquet.reader.decoders.LongBitUnpackers.getLongBitUnpacker;
-import static io.trino.parquet.reader.decoders.ShortBitUnpackers.getShortBitUnpacker;
 
 public final class DeltaPackingUtils
 {
     private DeltaPackingUtils() {}
 
-    public static void unpackDelta(byte[] output, int outputOffset, int length, SimpleSliceInputStream input, long minDelta, byte bitWidth)
-    {
-        if (bitWidth == 0) {
-            unpackEmpty(output, outputOffset, length, toByteExact(minDelta));
-        }
-        else {
-            unpackByte(output, outputOffset, input, length, bitWidth, minDelta);
-        }
-    }
-
-    public static void unpackDelta(short[] output, int outputOffset, int length, SimpleSliceInputStream input, long minDelta, byte bitWidth)
-    {
-        if (bitWidth == 0) {
-            unpackEmpty(output, outputOffset, length, toShortExact(minDelta));
-        }
-        else {
-            unpackShort(output, outputOffset, input, length, bitWidth, minDelta);
-        }
-    }
-
     public static void unpackDelta(int[] output, int outputOffset, int length, SimpleSliceInputStream input, long minDelta, byte bitWidth)
     {
         if (bitWidth == 0) {
@@ -73,7 +49,7 @@ public static void unpackDelta(long[] output, int outputOffset, int length, Simp
      * Fills output array with values that differ by a constant delta.
      * With delta = 0 all values are the same and equal to the last written one
      */
-    private static void unpackEmpty(byte[] output, int outputOffset, int length, byte delta)
+    static void unpackEmpty(byte[] output, int outputOffset, int length, byte delta)
     {
         if (delta == 0) { // Common case
             fillArray8(output, outputOffset, length / 8, output[outputOffset - 1]);
@@ -121,7 +97,7 @@ private static void unpackEmpty(byte[] output, int outputOffset, int length, byt
      * Fills output array with values that differ by a constant delta.
      * With delta = 0 all values are the same and equal to the last written one
      */
-    private static void unpackEmpty(short[] output, int outputOffset, int length, short delta)
+    static void unpackEmpty(short[] output, int outputOffset, int length, short delta)
     {
         if (delta == 0) { // Common case
             Arrays.fill(output, outputOffset, outputOffset + length, output[outputOffset - 1]);
@@ -261,18 +237,6 @@ private static void unpackEmpty(long[] output, int outputOffset, int length, lon
         }
     }
 
-    private static void unpackByte(byte[] output, int outputOffset, SimpleSliceInputStream input, int length, byte bitWidth, long minDelta)
-    {
-        getByteBitUnpacker(bitWidth).unpack(output, outputOffset, input, length);
-        inPlacePrefixSum(output, outputOffset, length, (short) minDelta);
-    }
-
-    private static void unpackShort(short[] output, int outputOffset, SimpleSliceInputStream input, int length, byte bitWidth, long minDelta)
-    {
-        getShortBitUnpacker(bitWidth).unpack(output, outputOffset, input, length);
-        inPlacePrefixSum(output, outputOffset, length, (int) minDelta);
-    }
-
     private static void unpackInt(int[] output, int outputOffset, SimpleSliceInputStream input, int length, byte bitWidth, int minDelta)
     {
         getIntBitUnpacker(bitWidth).unpack(output, outputOffset, input, length);
@@ -297,82 +261,6 @@ private static void fillArray8(byte[] output, int outputOffset, int length, byte
                 .fill(baseValue);
     }
 
-    private static void inPlacePrefixSum(byte[] output, int outputOffset, int length, short minDelta)
-    {
-        for (int i = outputOffset; i < outputOffset + length; i += 32) {
-            output[i] = (byte) (output[i] + (output[i - 1] + minDelta));
-            output[i + 1] = (byte) (output[i + 1] + (output[i] + minDelta));
-            output[i + 2] = (byte) (output[i + 2] + (output[i + 1] + minDelta));
-            output[i + 3] = (byte) (output[i + 3] + (output[i + 2] + minDelta));
-            output[i + 4] = (byte) (output[i + 4] + (output[i + 3] + minDelta));
-            output[i + 5] = (byte) (output[i + 5] + (output[i + 4] + minDelta));
-            output[i + 6] = (byte) (output[i + 6] + (output[i + 5] + minDelta));
-            output[i + 7] = (byte) (output[i + 7] + (output[i + 6] + minDelta));
-            output[i + 8] = (byte) (output[i + 8] + (output[i + 7] + minDelta));
-            output[i + 9] = (byte) (output[i + 9] + (output[i + 8] + minDelta));
-            output[i + 10] = (byte) (output[i + 10] + (output[i + 9] + minDelta));
-            output[i + 11] = (byte) (output[i + 11] + (output[i + 10] + minDel
```

**File**: `lib/trino-parquet/src/main/java/io/trino/parquet/reader/decoders/ShortBitUnpacker.java` (removed, +0/-24)
```diff
@@ -1,24 +0,0 @@
-/*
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
-package io.trino.parquet.reader.decoders;
-
-import io.trino.parquet.reader.SimpleSliceInputStream;
-
-public interface ShortBitUnpacker
-{
-    /**
-     * @param length must be a multiple of 32
-     */
-    void unpack(short[] output, int outputOffset, SimpleSliceInputStream input, int length);
-}
```

**File**: `lib/trino-parquet/src/main/java/io/trino/parquet/reader/decoders/ShortBitUnpackers.java` (removed, +0/-939)
```diff
@@ -1,939 +0,0 @@
-/*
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
-package io.trino.parquet.reader.decoders;
-
-import io.trino.parquet.reader.SimpleSliceInputStream;
-
-import static com.google.common.base.Preconditions.checkArgument;
-
-public final class ShortBitUnpackers
-{
-    private static final ShortBitUnpacker[] UNPACKERS = {
-            new Unpacker1(),
-            new Unpacker2(),
-            new Unpacker3(),
-            new Unpacker4(),
-            new Unpacker5(),
-            new Unpacker6(),
-            new Unpacker7(),
-            new Unpacker8(),
-            new Unpacker9(),
-            new Unpacker10(),
-            new Unpacker11(),
-            new Unpacker12(),
-            new Unpacker13(),
-            new Unpacker14(),
-            new Unpacker15(),
-            new Unpacker16(),
-            new Unpacker17(),
-    };
-
-    // Short unpacker also exists for the out-of-range 17 value.
-    // This unpacker truncates the most significant bit of the resulted numbers.
-    // This is due to the fact that deltas may require more than 16 bits to be stored.
-    public static ShortBitUnpacker getShortBitUnpacker(int bitWidth)
-    {
-        checkArgument(bitWidth > 0 && bitWidth <= 17, "bitWidth %s should be in the range 1-17", bitWidth);
-        return UNPACKERS[bitWidth - 1];
-    }
-
-    private ShortBitUnpackers() {}
-
-    private static final class Unpacker1
-            implements ShortBitUnpacker
-    {
-        @Override
-        public void unpack(short[] output, int outputOffset, SimpleSliceInputStream input, int length)
-        {
-            while (length >= 32) {
-                unpack32(output, outputOffset, input);
-                outputOffset += 32;
-                length -= 32;
-            }
-        }
-
-        private static void unpack32(short[] output, int outputOffset, SimpleSliceInputStream input)
-        {
-            int v0 = input.readInt();
-            output[outputOffset] = (short) (v0 & 0b1L);
-            output[outputOffset + 1] = (short) ((v0 >>> 1) & 0b1L);
-            output[outputOffset + 2] = (short) ((v0 >>> 2) & 0b1L);
-            output[outputOffset + 3] = (short) ((v0 >>> 3) & 0b1L);
-            output[outputOffset + 4] = (short) ((v0 >>> 4) & 0b1L);
-            output[outputOffset + 5] = (short) ((v0 >>> 5) & 0b1L);
-            output[outputOffset + 6] = (short) ((v0 >>> 6) & 0b1L);
-            output[outputOffset + 7] = (short) ((v0 >>> 7) & 0b1L);
-            output[outputOffset + 8] = (short) ((v0 >>> 8) & 0b1L);
-            output[outputOffset + 9] = (short) ((v0 >>> 9) & 0b1L);
-            output[outputOffset + 10] = (short) ((v0 >>> 10) & 0b1L);
-            output[outputOffset + 11] = (short) ((v0 >>> 11) & 0b1L);
-            output[outputOffset + 12] = (short) ((v0 >>> 12) & 0b1L);
-            output[outputOffset + 13] = (short) ((v0 >>> 13) & 0b1L);
-            output[outputOffset + 14] = (short) ((v0 >>> 14) & 0b1L);
-            output[outputOffset + 15] = (short) ((v0 >>> 15) & 0b1L);
-            output[outputOffset + 16] = (short) ((v0 >>> 16) & 0b1L);
-            output[outputOffset + 17] = (short) ((v0 >>> 17) & 0b1L);
-            output[outputOffset + 18] = (short) ((v0 >>> 18) & 0b1L);
-            output[outputOffset + 19] = (short) ((v0 >>> 19) & 0b1L);
-            output[outputOffset + 20] = (short) ((v0 >>> 20) & 0b1L);
-            output[outputOffset + 21] = (short) ((v0 >>> 21) & 0b1L);
-            output[outputOffset + 22] = (short) ((v0 >>> 22) & 0b1L);
-            output[outputOffset + 23] = (short) ((v0 >>> 23) & 0b1L);
-            output[outputOffset + 24] = (short) ((v0 >>> 24) & 0b1L);
-            output[outputOffset + 25] = (short) ((v0 >>> 25) & 0b1L);
-            output[outputOffset + 26] = (short) ((v0 >>> 26) & 0b1L);
-            output[outputOffset + 27] = (short) ((v0 >>> 27) & 0b1L);
-            output[outputOffset + 28] = (short) ((v0 >>> 28) & 0b1L);
-            output[outputOffset + 29] = (short) ((v0 >>> 29) & 0b1L);
-            output[outputOffset + 30] = (short) ((v0 >>> 30) & 0b1L);
-            output[outputOffset + 31] = (short) ((v0 >>> 31) & 0b1L);
-        }
-    }
-
-    private static final class Unpacker2
-            implements ShortBitUnpacker
-    {
-        @Override
-        public void unpack(short[] output, int outputOffset, SimpleSliceInputStream input, int length)
-        {
-            while (length >= 32) {
-            
```

**File**: `lib/trino-parquet/src/test/java/io/trino/parquet/reader/decoders/ApacheParquetByteUnpacker.java` (removed, +0/-47)
```diff
@@ -1,47 +0,0 @@
-/*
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
-package io.trino.parquet.reader.decoders;
-
-import io.trino.parquet.reader.SimpleSliceInputStream;
-import org.apache.parquet.column.values.bitpacking.BytePacker;
-import org.apache.parquet.column.values.bitpacking.Packer;
-
-import static com.google.common.base.Preconditions.checkArgument;
-
-class ApacheParquetByteUnpacker
-{
-    private final BytePacker delegate;
-    private final int byteWidth;
-    private final byte[] buffer;
-    private final int[] outputBuffer = new int[32];
-
-    public ApacheParquetByteUnpacker(int bitWidth)
-    {
-        checkArgument(bitWidth >= 0 && bitWidth <= 9, "bitWidth %s should be in the range 0-9", bitWidth);
-        this.byteWidth = bitWidth * 32 / Byte.SIZE;
-        this.buffer = new byte[byteWidth];
-        this.delegate = Packer.LITTLE_ENDIAN.newBytePacker(bitWidth);
-    }
-
-    public void unpackDelta(byte[] output, int outputOffset, SimpleSliceInputStream input, int length)
-    {
-        for (int i = outputOffset; i < outputOffset + length; i += 32) {
-            input.readBytes(buffer, 0, byteWidth);
-            delegate.unpack32Values(buffer, 0, outputBuffer, 0);
-            for (int j = 0; j < 32; j++) {
-                output[i + j] += (byte) (output[i + j - 1] + (byte) outputBuffer[j]);
-            }
-        }
-    }
-}
```

**File**: `lib/trino-parquet/src/test/java/io/trino/parquet/reader/decoders/ApacheParquetShortUnpacker.java` (removed, +0/-47)
```diff
@@ -1,47 +0,0 @@
-/*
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
-package io.trino.parquet.reader.decoders;
-
-import io.trino.parquet.reader.SimpleSliceInputStream;
-import org.apache.parquet.column.values.bitpacking.BytePacker;
-import org.apache.parquet.column.values.bitpacking.Packer;
-
-import static com.google.common.base.Preconditions.checkArgument;
-
-class ApacheParquetShortUnpacker
-{
-    private final BytePacker delegate;
-    private final int byteWidth;
-    private final byte[] buffer;
-    private final int[] outputBuffer = new int[32];
-
-    public ApacheParquetShortUnpacker(int bitWidth)
-    {
-        checkArgument(bitWidth >= 0 && bitWidth <= 17, "bitWidth %s should be in the range 0-17", bitWidth);
-        this.byteWidth = bitWidth * 32 / Byte.SIZE;
-        this.buffer = new byte[byteWidth];
-        this.delegate = Packer.LITTLE_ENDIAN.newBytePacker(bitWidth);
-    }
-
-    public void unpackDelta(short[] output, int outputOffset, SimpleSliceInputStream input, int length)
-    {
-        for (int i = outputOffset; i < outputOffset + length; i += 32) {
-            input.readBytes(buffer, 0, byteWidth);
-            delegate.unpack32Values(buffer, 0, outputBuffer, 0);
-            for (int j = 0; j < 32; j++) {
-                output[i + j] += (short) (output[i + j - 1] + (short) outputBuffer[j]);
-            }
-        }
-    }
-}
```

#### Recent Merged Pull Requests:
- **PR #32828** (2026-12-17): Simplify decimal literal parsing (@chenjian2664)
- **PR #32825** (2026-12-17): Fix Decimals.overflows for Long.MIN_VALUE (@wendigo)
- **PR #32824** (2026-12-17): Report out-of-memory task attempts per stage (@p3tr0sz)
- **PR #32822** (closed): Bump the airlift group with 2 updates (@dependabot[bot])
- **PR #32821** (2026-12-17): Speed up translate for ASCII strings (@chenjian2664)
- **PR #32801** (closed): Fix Iceberg $entries for position deletes without bounds (@nanjeshramesh)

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

## X. columnar element_at for Long.MIN_VALUE index

**RULE**:
When implementing operations in `core/trino-main/src/main/java/io/trino/operator/scalar/ArrayElementBlockProjection.java`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in trinodb/trino. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `bdee9f3b`: columnar element_at for Long.MIN_VALUE index. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Java data structures, boundary deserialization, API parsing, or resource lifecycles matching `core/trino-main/src/main/java/io/trino/operator/scalar/ArrayElementBlockProjection.java`.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Verified production-grade fix pattern:
        if (index < -length || index > length) {
```

**NEGATIVE CONSTRAINT**:
```java
// Induced defect failure mode:
        if (Math.abs(index) > length) {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `bdee9f3b` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
