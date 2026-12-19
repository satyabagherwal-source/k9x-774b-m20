# Domain I — Content & Information Intelligence: Content & Information Intelligence: apache-pinot-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "apache-pinot-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T07:13:01.503Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-apache-pinot-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache-pinot-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T07:13:01.503Z`  
> **Learning ID**: `LEARN-EVO-apache-pinot-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), G (Architecture Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), E (Creative Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from apache-pinot-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/apache-pinot-learnings.md`  
> **Source**: github ([https://github.com/apache/pinot](https://github.com/apache/pinot))  
> **Source Version**: `cfc3152c`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-19T07:12:48.405Z  
> **Learning ID**: `learn-github-apache-pinot`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): apache/pinot

> **Canonical Artifact**: `07_PROJECT_LEARNING/apache-pinot-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/apache/pinot](https://github.com/apache/pinot))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-19T07:12:48.397Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `apache/pinot`
- **Description**: Apache Pinot: a real-time analytics database for low-latency SQL and vector search, serving user-facing and agent-facing applications
- **Primary Language / Ecosystem**: Java
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 6185 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `pinot-controller/src/main/resources/app/app_state.ts`
```
/**
 * Licensed to the Apache Software Foundation (ASF) under one
 * or more contributor license agreements.  See the NOTICE file
 * distributed with this work for additional information
 * regarding copyright ownership.  The ASF licenses this file
 * to you under the Apache License, Version 2.0 (the
 * "License"); you may not use this file except in compliance
 * with the License.  You may obtain a copy of the License at
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing,
 * software distributed under the License is distributed on an
 * "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
 * KIND, either express or implied.  See the License for the
 * specific language governing permissions and limitations
 * under the License.
 */

 import { AuthWorkflow } from "Models";
import { DEFAULT_TIMEZONE_FALLBACK } from './utils/TimezoneUtils';

class app_state {
  queryConsoleOnlyView: boolean;
  authWorkflow: AuthWorkflow;
  authToken: string | null;
  columnNameSeparator: string = '#$%';
  hideQueryConsoleTab: boolean;
  username: string;
  role: string;
  timezone: string = DEFAULT_TIMEZONE_FALLBACK;
}

export default new app_state();

```

### Core Architecture Module: `pinot-controller/src/main/resources/app/components/SegmentStatusRenderer.tsx`
```
/**
 * Licensed to the Apache Software Foundation (ASF) under one
 * or more contributor license agreements.  See the NOTICE file
 * distributed with this work for additional information
 * regarding copyright ownership.  The ASF licenses this file
 * to you under the Apache License, Version 2.0 (the
 * "License"); you may not use this file except in compliance
 * with the License.  You may obtain a copy of the License at
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing,
 * software distributed under the License is distributed on an
 * "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
 * KIND, either express or implied.  See the License for the
 * specific language governing permissions and limitations
 * under the License.
 */

import {
  Box,
  Chip,
  CircularProgress,
  IconButton,
  makeStyles,
  Tooltip,
} from "@material-ui/core";
import { HelpOutlineOutlined } from "@material-ui/icons";
import { getSegmentLevelDebugDetails } from "../requests";
import CustomCodemirror from "./CustomCodemirror";
import CustomDialog from "./CustomDialog";
import { NotificationContext } from "./Notification/NotificationContext";
import clsx from "clsx";
import { DISPLAY_SEGMENT_STATUS, SegmentDebugDetails } from "Models";
import React, { useContext, useEffect, useState } from "react";

const useStyles = makeStyles((theme) => ({
  error: {
    color: theme.palette.error.main,
    border: `1px solid ${theme.palette.error.main}`,
  },
  success: {
    color: theme.palette.success.main,
    border: `1px solid ${theme.palette.success.main}`,
  },
  warning: {
    color: theme.palette.warning.main,
    border: `1px solid ${theme.palette.warning.main}`,
  },
  segmentDebugDetails: {
    "& .CodeMirror": { fontSize: 14, height: "100%" },
    maxHeight: 500,
  },
}));

interface SegmentStatusRendererProps {
  status: DISPLAY_SEGMENT_STATUS;
  segmentName: string;
  tableName: string;
}

export enum StatusColor {
  Error = "error",
  Warning = "warning",
  Success = "success",
}

export const SegmentStatusRenderer = ({
  status,
  segmentName,
  tableName,
}: SegmentStatusRendererProps) => {
  const { dispatch: notify } = useContext(NotificationContext);
  const [statusTooltipTitle, setStatusTooltipTitle] = useState<string>("");
  const [statusColor, setStatusColor] = useState<StatusColor | null>(
    null
  );
  const [errorDetailsVisible, setErrorDetailsVisible] =
    useState<boolean>(false);
  const [segmentDebugDetails, setSegmentDebugDetails] =
    useState<SegmentDebugDetails | null>(null);
  const segmentStatusRendererClasses = useStyles();

  useEffect(() => {
    initializeValues();
  }, [status]);

  const initializeValues = () => {
    switch (status) {
      case DISPLAY_SEGMENT_STATUS.GOOD: {
        setStatusColor(StatusColor.Success);
        setStatusTooltipTitle("All the servers of this segment are ONLINE/CONSUMING");

        break;
      }
      case DISPLAY_SEGMENT_STATUS.BAD: {
        setStatusColor(StatusColor.Error);
        setStatusTooltipTitle("One or more servers of this segment are in ERROR state");

        break;
      }
      case DISPLAY_SEGMENT_STATUS.UPDATING: {
        setStatusColor(StatusColor.Warning);
        setStatusTooltipTitle("External view is OFFLINE or missing for one or more servers of this segment");

        break;
      }
    }
  };

  const fetchSegmentErrorDetails = async () => {
    setSegmentDebugDetails(null);
    try {
      const segmentDebugDetails = await getSegmentLevelDebugDetails(
        tableName,
        segmentName
      );
      setSegmentDebugDetails(segmentDebugDetails);
    } catch (error) {
      notify({
        type: "error",
        message: "Error occurred while fetching segment debug details.",
        show: true,
      });
      setSegmentDebugDetails({} as SegmentDebugDetails);
    }
  };

  const handleShowErrorDetailsClick = () => {
    setErrorDetailsVisible(true);
    fetchSegmentErrorDetails();
  };

  const handleHideErrorDetails = () => {
    setErrorDetailsVisible(false);
  };

  return (
    <>
      <Tooltip arrow title={statusTooltipTitle} placement="top">
        <Chip
          className={clsx([segmentStatusRendererClasses[statusColor]])}
          label={status}
          variant="outlined"
        />
      </Tooltip>

      {/* Only show when segment status is bad */}
      {status === DISPLAY_SEGMENT_STATUS.BAD && (
        <>
          <Tooltip
            title="Click to show segment error details"
            arrow
            placement="top"
          >
            <IconButton onClick={handleShowErrorDetailsClick}>
              <HelpOutlineOutlined fontSize="small" />
            </IconButton>
          </Tooltip>
          <CustomDialog
            title="Segment Debug Details"
            open={errorDetailsVisible}
            handleClose={handleHideErrorDetails}
            showOkBtn={false}
          >
            {/* Loading */}
            {!segmentDebugDetails && (
              <Box display="flex" justifyContent="center"><CircularProgress /></Box>
            )}
            {segmentDebugDetails && (
              <CustomCodemirror
                showLineWrapToggle
                customClass={segmentStatusRendererClasses.segmentDebugDetails}
                data={segmentDebugDetails}
              />
            )}
          </CustomDialog>
        </>
      )}
    </>
  );
};

```

### Core Architecture Module: `pinot-controller/src/main/resources/app/pages/TaskQueue.tsx`
```
/**
 * Licensed to the Apache Software Foundation (ASF) under one
 * or more contributor license agreements.  See the NOTICE file
 * distributed with this work for additional information
 * regarding copyright ownership.  The ASF licenses this file
 * to you under the Apache License, Version 2.0 (the
 * "License"); you may not use this file except in compliance
 * with the License.  You may obtain a copy of the License at
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing,
 * software distributed under the License is distributed on an
 * "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
 * KIND, either express or implied.  See the License for the
 * specific language governing permissions and limitations
 * under the License.
 */

import React, { useEffect, useState } from 'react';
import { get, map } from 'lodash';
import { TableData } from 'Models';
import { Grid, makeStyles } from '@material-ui/core';
import SimpleAccordion from '../components/SimpleAccordion';
import CustomButton from '../components/CustomButton';
import PinotMethodUtils from '../utils/PinotMethodUtils';
import { useConfirm } from '../components/Confirm';
import CustomizedTables from '../components/Table';
import { cleanupTasks } from '../requests';

const useStyles = makeStyles(() => ({
  gridContainer: {
    padding: 20,
    backgroundColor: 'white',
    maxHeight: 'calc(100vh - 70px)',
    overflowY: 'auto'
  },
  operationDiv: {
    border: '1px #BDCCD9 solid',
    borderRadius: 4,
    marginBottom: 20
  },
  body: {
    borderTop: '1px solid #BDCCD9',
    fontSize: '16px',
    lineHeight: '3rem',
    paddingLeft: '15px',
  },
  highlightBackground: {
    border: '1px #4285f4 solid',
    backgroundColor: 'rgba(66, 133, 244, 0.05)',
    borderRadius: 4,
    marginBottom: '20px',
  },
}));

const TaskQueue = (props) => {
  const classes = useStyles();
  const { taskType } = props.match.params;

  const [fetching, setFetching] = useState(true);
  const [taskInfo, setTaskInfo] = useState([]);
  const [tables, setTables] = useState<TableData>({ records: [], columns: ['Name'] });

  const fetchData = async () => {
    setFetching(true);
    const taskInfoRes = await PinotMethodUtils.getTaskInfo(taskType);
    const tablesResponse:any = await PinotMethodUtils.getTableData({ taskType });
    setTaskInfo(taskInfoRes);
    setTables((prevState): TableData => {
      const _records = map(get(tablesResponse, 'tables', []), table => [table]);
      return { ...prevState, records: _records };
    });
    setFetching(false);
  };

  useEffect(() => {
    fetchData();
  }, []);

  const handleStopAll = async () => {
    await PinotMethodUtils.stopAllTasks(taskType);
    await fetchData();
    stopAllConfirm.setConfirmDialog(false);
  };

  const stopAllConfirm = useConfirm({
    dialogTitle: 'Stop all tasks',
    dialogContent: 'Are you sure want to stop all the tasks?',
    successCallback: handleStopAll
  });

  const handleResumeAll = async () => {
    await PinotMethodUtils.resumeAllTasks(taskType);
    await fetchData();
    resumeAllConfirm.setConfirmDialog(false);
  };

  const resumeAllConfirm = useConfirm({
    dialogTitle: 'Resume all tasks',
    dialogContent: 'Are you sure want to resume all the tasks?',
    successCallback: handleResumeAll
  });

  const handleCleanupAll = async () => {
    await PinotMethodUtils.cleanupAllTasks(taskType);
    cleanupAllConfirm.setConfirmDialog(false);
  };

  const cleanupAllConfirm = useConfirm({
    dialogTitle: 'Cleanup all tasks',
    dialogContent: 'Are you sure want to cleanup all the tasks?',
    successCallback: handleCleanupAll
  });

  const handleDeleteAll = async () => {
    await PinotMethodUtils.deleteAllTasks(taskType);
    deleteAllConfirm.setConfirmDialog(false);
  };

  const deleteAllConfirm = useConfirm({
    dialogTitle: 'Delete all tasks',
    dialogContent: 'Are you sure want to delete all the tasks?',
    successCallback: handleDeleteAll
  });

  return (
    <Grid item xs className={classes.gridContainer}>
      <div className={classes.operationDiv}>
        <SimpleAccordion
          headerTitle="Operations"
          showSearchBox={false}
        >
          <div>
            <CustomButton
              onClick={() => stopAllConfirm.setConfirmDialog(true)}
              tooltipTitle="Stop all running/pending tasks (as well as the task queue) for the given task type. Any new task added will not be picked up until Task Queue is resumed. This is not an instant operation, and the task may take some more time to actually stop."
              enableTooltip={true}
            >
              Stop All
            </CustomButton>
            <CustomButton
              onClick={() => resumeAllConfirm.setConfirmDialog(true)}
              tooltipTitle="Resume all stopped tasks (as well as the task queue) for the given task type. Resumed tasks start from the beginning of the task."
              enableTooltip={true}
            >
              Resume All
            </CustomButton>
            <CustomButton
              onClick={() => cleanupAllConfirm.setConfirmDialog(true)}
              tooltipTitle="Clean up finished tasks (COMPLETED, FAILED) for the given task type. This has no impact on the executing tasks. This happens periodically "
              enableTooltip={true}
            >
              Cleanup All
            </CustomButton>
            <CustomButton
              onClick={() => deleteAllConfirm.setConfirmDialog(true)}
              tooltipTitle="Delete all tasks (as well as the task queue) for the given task type."
              enableTooltip={true}
            >
              Delete All
            </CustomButton>
          </div>
        </SimpleAccordion>
      </div>
      <div className={classes.highlightBackground}>
        {/* <TableToolbar name="Summary" showSearchBox={false} /> */}
        <Grid container className={classes.body}>
          <Grid item xs={4}>
            <strong>Task Type:</strong> {taskType}
          </Grid>
          <Grid item xs={4}>
            <strong>Task Queue Status:</strong> {get(taskInfo, '1', null)}
          </Grid>
          <Grid item xs={4}>
            <strong>Num Tasks: </strong>
            {get(taskInfo, '0', null)}
          </Grid>
        </Grid>
      </div>
      {!fetching && (
        <CustomizedTables
          title="Tables"
          data={tables}
          showSearchBox={true}
          inAccordionFormat={true}
          addLinks
          baseURL={`/task-queue/${taskType}/tables/`}
        />
      )}
      {stopAllConfirm.confirmComponent}
      {resumeAllConfirm.confirmComponent}
      {cleanupAllConfirm.confirmComponent}
      {deleteAllConfirm.confirmComponent}
    </Grid>
  );
};

export default TaskQueue;

```

### Core Architecture Module: `pinot-controller/src/main/resources/app/pages/TaskQueueTable.tsx`
```
/**
 * Licensed to the Apache Software Foundation (ASF) under one
 * or more contributor license agreements.  See the NOTICE file
 * distributed with this work for additional information
 * regarding copyright ownership.  The ASF licenses this file
 * to you under the Apache License, Version 2.0 (the
 * "License"); you may not use this file except in compliance
 * with the License.  You may obtain a copy of the License at
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing,
 * software distributed under the License is distributed on an
 * "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
 * KIND, either express or implied.  See the License for the
 * specific language governing permissions and limitations
 * under the License.
 */

import React, { useEffect, useState, useContext } from 'react';
import { get, keys, last } from 'lodash';
import moment from 'moment';
import { formatTimeInTimezone } from '../utils/TimezoneUtils';
import { useTimezone } from '../contexts/TimezoneContext';
import { UnControlled as CodeMirror } from 'react-codemirror2';
import { Grid, makeStyles, Box } from '@material-ui/core';
import { NotificationContext } from '../components/Notification/NotificationContext';
import SimpleAccordion from '../components/SimpleAccordion';
import CustomButton from '../components/CustomButton';
import { useConfirm } from '../components/Confirm';
import PinotMethodUtils from '../utils/PinotMethodUtils';
import useScheduleAdhocModal from '../components/useScheduleAdhocModal';
import useMinionMetadata from '../components/useMinionMetaData';
import useTaskListing from '../components/useTaskListing';
import { Typography } from '@material-ui/core';

const jsonoptions = {
  lineNumbers: true,
  mode: 'application/json',
  styleActiveLine: true,
  gutters: ['CodeMirror-lint-markers'],
  theme: 'default',
  readOnly: true
};

const useStyles = makeStyles(() => ({
  gridContainer: {
    padding: 20,
    backgroundColor: 'white',
    maxHeight: 'calc(100vh - 70px)',
    overflowY: 'auto'
  },
  operationDiv: {
    border: '1px #BDCCD9 solid',
    borderRadius: 4,
    marginBottom: 20
  },
  body: {
    borderTop: '1px solid #BDCCD9',
    fontSize: '16px',
    lineHeight: '3rem',
    paddingLeft: '15px',
  },
  highlightBackground: {
    border: '1px #4285f4 solid',
    backgroundColor: 'rgba(66, 133, 244, 0.05)',
    borderRadius: 4,
    marginBottom: '20px',
  },
  sqlDiv: {
    border: '1px #BDCCD9 solid',
    borderRadius: 4,
    marginBottom: '20px',
  },
  queryOutput: {
    border: '1px solid #BDCCD9',
    '& .CodeMirror': { height: 532 },
  },
}));

const TaskQueueTable = (props) => {
  const classes = useStyles();
  const { currentTimezone } = useTimezone();
  const { taskType, queueTableName: tableName } = props.match.params;

  const {dispatch} = useContext(NotificationContext);
  const [fetching, setFetching] = useState(true);
  const [jobDetail, setJobDetail] = useState({});
  const [tableDetail, setTableDetail] = useState({});
  const [mostRecentErrorRunMessage, setMostRecentErrorRunMessage] = useState('');
  const scheduleAdhocModal = useScheduleAdhocModal();
  const minionMetadata = useMinionMetadata({ taskType, tableName });
  const taskListing = useTaskListing({ taskType, tableName });

  const fetchData = async () => {
    setFetching(true);
    const detail = await PinotMethodUtils.getScheduleJobDetail(tableName, taskType);
    const tableDetailRes = await PinotMethodUtils.getTableDetails(tableName);
    const taskGeneratorDebugData = await PinotMethodUtils.getTaskGeneratorDebugData(tableName, taskType);
    const mostRecentErrorRunMessagesTS = get(taskGeneratorDebugData, 'data.0.mostRecentErrorRunMessages', {});
    const mostRecentErrorRunMessagesTSLastTime = last(keys(mostRecentErrorRunMessagesTS).sort());
    setMostRecentErrorRunMessage(get(mostRecentErrorRunMessagesTS, mostRecentErrorRunMessagesTSLastTime, ''));
    setTableDetail(tableDetailRes);
    setJobDetail(detail);
    setFetching(false);
  };

  useEffect(() => {
    fetchData();
  }, [currentTimezone]);

  const handleScheduleNow = async () => {
    const res = await PinotMethodUtils.scheduleTaskAction(tableName, taskType);
    if (get(res, `${taskType}`, null) === null) {
      dispatch({
        type: 'error',
        message: (
          <Box>
            <Typography>
              Could not schedule task
            </Typography>
            <Typography>
              Task generation errors : {get(res, 'generationErrors', 'none')}
            </Typography>
            <Typography>
              Task scheduling errors : {get(res, 'schedulingErrors', 'none')}
            </Typography>
          </Box>
        ),
        show: true
      });
    } else if (get(res, `${taskType}`, null) === '') {
      dispatch({
        type: 'success',
        message: `No task to schedule`,
        show: true
      });
    } else {
      dispatch({
        type: 'success',
        message: `${get(res, `${taskType}`, null)} scheduled successfully`,
        show: true
      });
    }

    await fetchData();
    scheduleNowConfirm.setConfirmDialog(false);
  };

  const scheduleNowConfirm = useConfirm({
    dialogTitle: 'Schedule now',
    dialogContent: 'Are you sure want to schedule now?',
    successCallback: handleScheduleNow
  });

  const cronExpression = get(jobDetail, 'Triggers.0.CronExpression', '');
  const previousFireTime = get(jobDetail, 'Triggers.0.PreviousFireTime', 0);
  const nextFireTime = get(jobDetail, 'Triggers.0.NextFireTime', 0);

  return (
    <Grid item xs className={classes.gridContainer}>
      <div className={classes.operationDiv}>
        <SimpleAccordion
          headerTitle="Operations"
          showSearchBox={false}
        >
          <div>
            <CustomButton
              onClick={() => scheduleNowConfirm.setConfirmDialog(true)}
              tooltipTitle="Schedule now"
              enableTooltip={true}
            >
              Schedule Now
            </CustomButton>
            <CustomButton
              onClick={() => scheduleAdhocModal.handleOpen()}
              tooltipTitle="Execute ADHOC"
              enableTooltip={true}
            >
              Schedule ADHOC
            </CustomButton>
          </div>
        </SimpleAccordion>
      </div>
      <div className={classes.highlightBackground}>
        {/* <TableToolbar name="Summary" showSearchBox={false} /> */}
        <Grid container className={classes.body}>
          <Grid item xs={12}>
            <strong>Table Name:</strong> {tableName}
          </Grid>
          <Grid item xs={12}>
            <strong>Cron Schedule :</strong> {cronExpression}
          </Grid>
          <Grid item xs={12}>
            <strong>Previous Fire Time: </strong> {previousFireTime ? formatTimeInTimezone(previousFireTime) : '-'}
          </Grid>
          <Grid item xs={12}>
            <strong>Next Fire Time: </strong> {nextFireTime ? formatTimeInTimezone(nextFireTime) : '-'}
          </Grid>
        </Grid>
      </div>
      <Grid container spacing={2}>
        <Grid item xs={6}>
          <div className={classes.sqlDiv}>
            <SimpleAccordion
              headerTitle="Task Config"
              showSearchBox={false}
            >
              <CodeMirror
                options={jsonoptions}
                value={JSON.stringify(get(tableDetail, `OFFLINE.task.taskTypeConfigsMap.${taskType}`, {}), null, '  ')}
                className={classes.queryOutput}
                autoCursor={false}
              />
            </SimpleAccordion>
          </div>
        </Grid>
        <Grid item xs={6}>
          <div className={classes.sqlDiv}>
            {minionMetadata.content}
          </div>
          <div className={classes.sqlDiv}>
            <SimpleAccordion
              headerTitle="Scheduling Errors"
              showSearchBox={false}
            >
              <Box p={3} style={{ overflow: 'auto' }}>
                {mostRecentErrorRunMessage}
              </Box>
            </SimpleAccordion>
          </div>
        </Grid>
        <Grid item xs={12}>
          {taskListing.content}
        </Grid>
      </Grid>
      {scheduleAdhocModal.dialog}
      {scheduleNowConfirm.confirmComponent}
    </Grid>
  );
};

export default TaskQueueTable;

```

### Core Architecture Module: `pinot-controller/src/main/resources/app/utils/ChartConstants.ts`
```
/**
 * Licensed to the Apache Software Foundation (ASF) under one
 * or more contributor license agreements.  See the NOTICE file
 * distributed with this work for additional information
 * regarding copyright ownership.  The ASF licenses this file
 * to you under the Apache License, Version 2.0 (the
 * "License"); you may not use this file except in compliance
 * with the License.  You may obtain a copy of the License at
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing,
 * software distributed under the License is distributed on an
 * "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
 * KIND, either express or implied.  See the License for the
 * specific language governing permissions and limitations
 * under the License.
 */

// Standard chart colors matching the ECharts palette
export const CHART_COLORS = [
    "#5470C6", "#91CC75", "#EE6666", "#FAC858", "#73C0DE",
    "#3BA272", "#FC8452", "#9A60B4", "#EA7CCC", "#6E7074",
    "#546570", "#C4CCD3", "#F05B72", "#FF715E", "#FFAF51",
    "#FFE153", "#47B39C", "#5BACE1", "#32C5E9", "#96BFFF"
];

/**
 * Default number of series that can be rendered in the chart
 */
export const DEFAULT_SERIES_LIMIT = 40;

/**
 * Chart padding percentage for time axis and series
 */
export const CHART_PADDING_PERCENTAGE = 0.05; // 5%

/**
 * Get color for a series by index
 * @param index - The series index
 * @returns The color for the series
 */
export const getSeriesColor = (index: number): string => {
  return CHART_COLORS[index % CHART_COLORS.length];
};

```

### Core Architecture Module: `pinot-controller/src/main/resources/app/utils/PinotMethodUtils.ts`
```
/**
 * Licensed to the Apache Software Foundation (ASF) under one
 * or more contributor license agreements.  See the NOTICE file
 * distributed with this work for additional information
 * regarding copyright ownership.  The ASF licenses this file
 * to you under the Apache License, Version 2.0 (the
 * "License"); you may not use this file except in compliance
 * with the License.  You may obtain a copy of the License at
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing,
 * software distributed under the License is distributed on an
 * "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
 * KIND, either express or implied.  See the License for the
 * specific language governing permissions and limitations
 * under the License.
 */

import jwtDecode from 'jwt-decode';
import { get, each, isEqual, isArray, keys, union } from 'lodash';
import {
  DataTable,
  InstanceStatus,
  InstanceStatusCell,
  InstanceType,
  RebalanceTableSegmentJob,
  RebalanceTableSegmentJobs,
  SchemaInfo,
  SegmentMetadata,
  SqlException,
  SQLResult,
  TaskType,
} from 'Models';
import moment from 'moment';
import {
  getTenants,
  getInstances,
  getInstance,
  putInstance,
  setInstanceState,
  setTableState,
  dropInstance,
  getPeriodicTaskNames,
  runPeriodicTask,
  runPeriodicTaskWithErrors,
  getTaskTypes,
  getTaskTypeDebug,
  getTables,
  getTaskTypeTasksCount,
  getTaskTypeState,
  stopTasks,
  resumeTasks,
  cleanupTasks,
  deleteTasks,
  scheduleTask,
  executeTask,
  getJobDetail,
  getMinionMeta,
  getTasks,
  getTaskDebug,
  getTaskGeneratorDebug,
  getTasksSummary,
  getTaskCounts,
  getTaskStates,
  getCronSchedulerInformation,
  deleteSingleTask,
  getInstanceLogFiles,
  downloadInstanceLogFile,
  updateInstanceTags,
  getClusterConfig,
  getQueryTables,
  getTableSchema,
  getQueryResult,
  getTimeSeriesQueryResult,
  getTenantTable,
  getTableSize,
  getIdealState,
  getExternalView,
  getTenantTableDetails,
  getSegmentMetadata,
  reloadSegment,
  getTableJobs,
  getClusterInfo,
  zookeeperGetList,
  zookeeperGetData,
  zookeeperGetListWithStat,
  zookeeperGetStat,
  zookeeperPutData,
  zookeeperDeleteNode,
  getBrokerListOfTenant,
  getServerListOfTenant,
  deleteSegment,
  resetSegment,
  putTable,
  putSchema,
  deleteTable,
  deleteSchema,
  reloadAllSegments,
  reloadStatus,
  rebalanceServersForTable,
  rebalanceBrokersForTable,
  validateSchema,
  validateTable,
  saveSchema,
  saveTable,
  getSchema,
  getSchemaList,
  getState,
  getInfo,
  authenticateUser,
  getSegmentDebugInfo,
  requestTable,
  requestUserList,
  requestAddUser,
  requestDeleteUser,
  requestUpdateUser,
  getTaskProgress,
  getSegmentReloadStatus,
  getTaskRuntimeConfig,
  getSchemaInfo,
  getSegmentsStatus,
  getConsumingSegmentsInfo,
  getServerToSegmentsCount,
  pauseConsumption,
  resumeConsumption,
  getPauseStatus,
  getVersions,
  getLogicalTables,
  getLogicalTable,
  putLogicalTable,
  deleteLogicalTable
} from '../requests';
import { baseApi } from './axios-config';
import Utils from './Utils';
import { matchPath } from 'react-router-dom';
import RouterData from '../router';
import JSONbigBase from 'json-bigint';
const JSONbig = JSONbigBase({ storeAsString: true });

// This method is used to display tenants listing on cluster manager home page
// API: /tenants
// Expected Output: {columns: [], records: []}
const getTenantsData = () => {
  return getTenants().then(({ data }) => {
    const records = union(data.SERVER_TENANTS, data.BROKER_TENANTS);
    const serverPromiseArr = [], brokerPromiseArr = [], tablePromiseArr = [];
    const finalResponse = {
      columns: ['Tenant Name', 'Server', 'Broker', 'Tables'],
      records: []
    };
    records.map((record)=>{
      finalResponse.records.push([
        record
      ]);
      serverPromiseArr.push(getServerOfTenant(record));
      brokerPromiseArr.push(getBrokerOfTenant(record));
      tablePromiseArr.push(getTenantTable(record));
    });
    return Promise.all([
      Promise.all(serverPromiseArr),
      Promise.all(brokerPromiseArr),
      Promise.all(tablePromiseArr)
    ]).then((results)=>{
      const serversResponseData = results[0];
      const brokersResponseData = results[1];
      const tablesResponseData = results[2];

      tablesResponseData.map((tableResult, index)=>{
        const serverCount = serversResponseData[index]?.length || 0;
        const brokerCount = brokersResponseData[index]?.length || 0;
        const tablesCount = tableResult.data.tables.length
        finalResponse.records[index].push(serverCount, brokerCount, tablesCount);
      });
      return finalResponse;
    });
  });
};

// This method is used to fetch all instances on cluster manager home page
// API: /instances
// Expected Output: {CONTROLLER: ['Controller1', 'Controller2'], BROKER: ['Broker1', 'Broker2']}
const getAllInstances = () => {
  return getInstances().then(({ data }) => {
    const instanceTypeToInstancesMap: DataTable = {
      [InstanceType.CONTROLLER]: [],
      [InstanceType.BROKER]: [],
      [InstanceType.SERVER]: [],
      [InstanceType.MINION]: []
    };

    data.instances.forEach((instance) => {
      const instanceType =  instance.split('_')[0].toUpperCase();
      if (instanceTypeToInstancesMap[instanceType]) {
        instanceTypeToInstancesMap[instanceType].push(instance);
      }
    });

    return instanceTypeToInstancesMap;
  });
};

// This method is used to display instance data on cluster manager home page
// API: /instances/:instanceName
// Expected Output: {columns: [], records: []}
const getInstanceData = (instances, liveInstanceArr) => {
  const promiseArr = [...instances.map((inst) => getInstance(inst))];

  return Promise.all(promiseArr).then(async (result) => {
    // First, get all instance configs
    const instanceRecords = result.map(({ data }) => {
      const isAlive = liveInstanceArr.indexOf(data.instanceName) > -1;
      const isEnabled = data.enabled;
      const queriesDisabled = data.queriesDisabled === 'true' || data.queriesDisabled === true;
      const shutdownInProgress = data.shutdownInProgress === true;
      
      return {
        instanceName: data.instanceName,
        enabled: data.enabled,
        hostName: data.hostName,
        port: data.port,
        adminPort: data.adminPort,
        isAlive,
        isEnabled,
        queriesDisabled,
        shutdownInProgress
      };
    });

    // Then check health endpoints for alive instances
    const healthCheckPromises = instanceRecords.map(async (record) => {

      let status: InstanceStatusCell = {value: InstanceStatus.DEAD, tooltip: 'Instance is not running'};

      if (!record.isAlive) {
        return { ...record, healthStatus: status };
      }

      if (record.shutdownInProgress) {
        status = {value: InstanceStatus.UNHEALTHY, tooltip: 'Instance is running but is starting up or shutting down'};
      } else if (!record.isEnabled) {
        status = {value: InstanceStatus.INSTANCE_DISABLED, tooltip: 'Instance has been disabled in helix'};
      } else if (record.queriesDisabled) {
        status = {value: InstanceStatus.QUERIES_DISABLED, tooltip: 'Instance running but has queries disabled'};
      } else {
        status = {value: InstanceStatus.HEALTHY, tooltip: 'Instance is healthy and ready to serve requests'};
      }

      return { ...record, healthStatus: status };
    });

    const recordsWithHealth = await Promise.all(healthCheckPromises);

    return {
      columns: ['Instance Name', 'Enabled', 'Hostname', 'Port', 'Status'],
      records: recordsWithHealth.map(record => [
        record.instanceName,
        record.enabled,
        record.hostName,
        record.port,
        record.healthStatus
      ])
    };
  });
};

// This method is used to fetch cluster name
// API: /cluster/info
// Expected Output: {clusterName: ''}
const getClusterName = () => {
  return getClusterInfo().then(({ data }) => {
    return data.clusterName;
  });
};

// This method is used to fetch array of live instances name
// API: /zk/ls?path=:ClusterName/LIVEINSTANCES
// Expected Output: []
const getLiveInstance = (clusterName: string) => {
  const params = encodeURIComponent(`/${clusterName}/LIVEINSTANCES`);
  return zookeeperGetList(params).then((data) => {
    return data;
  });
};

const getLiveInstances = () => {
  let localclusterName: string | null = localStorage.getItem('pinot_ui:clusterName');
  let clusterNameRes: Promise<string>;
  if(!localclusterName || localclusterName === ''){
    clusterNameRes = getClusterName();
  } else {
    clusterNameRes = Promise.resolve(localclusterName);
  }
  return clusterNameRes.then((clusterName) => {
    return getLiveInstance(clusterName);
  });
};

// This method is used to diaplay cluster congifuration on cluster manager home page
// API: /cluster/configs
// Expected Output: {columns: [], records: []}
const getClusterConfigData = () => {
  return getClusterConfig().then(({ data }) => {
    return {
      columns: ['Property', 'Value'],
      records: [...Object.keys(data).map((key) => [key, data[key]])],
    };
  });
};

// This method is used to fetch cluster congifuration
// API: /cluster/configs
// Expected Output: {key: value}
const getClusterConfigJSON = () => {
  return getClusterConfig().then(({ data }) => {
    return data;
  });
};

// This method is used to display table listing on query page
// API: /tables
// Expected Output: {columns: [], records: []}
const getQueryTablesList = ({bothType = false}) => {
  const promiseArr = bothType ? [getQueryTables('realtime'), getQueryTables('offline')] : [getQueryTables()];

  return Promise.all(promiseArr).then((results) => {
    const responseObj = {
      columns: ['Tables'],
      records:  []
    };
    results.map((result)=>{
      result.data.tables.map((table)=>{
        responseObj.records.push([table]);
      });
    });
    return responseObj;
  });
};

// This method is used to display log
```

### Core Architecture Module: `pinot-controller/src/main/resources/app/utils/SortFunctions.tsx`
```
/**
 * Licensed to the Apache Software Foundation (ASF) under one
 * or more contributor license agreements.  See the NOTICE file
 * distributed with this work for additional information
 * regarding copyright ownership.  The ASF licenses this file
 * to you under the Apache License, Version 2.0 (the
 * "License"); you may not use this file except in compliance
 * with the License.  You may obtain a copy of the License at
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing,
 * software distributed under the License is distributed on an
 * "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
 * KIND, either express or implied.  See the License for the
 * specific language governing permissions and limitations
 * under the License.
 */

import {TableSortFunction} from "Models";
import app_state from "../app_state";


// table sorting requires a 1/-1 result. This helper function helps calculate this
// from any two results.
const valuesToResultNumber = (aRes: any, bRes: any, order: boolean): number => {
    if (aRes === bRes) {
        return 0;
    }
    const result = order ? aRes > bRes : aRes < bRes;
    return result ? 1 : -1;
}

const getCellValue = (row: any, column: string, index: number): any => {
    const cellValue = row[column+app_state.columnNameSeparator+index];
    if (cellValue && typeof cellValue === "object" && "value" in cellValue) {
        return cellValue.value;
    }
    return cellValue;
}

const normalizeCellValue = (value: any): string | number => {
    if (typeof value === "number") {
        return value;
    }
    if (value === null || value === undefined) {
        return "";
    }
    return value.toString().toLowerCase();
}

export const sortNumberOfSegments: TableSortFunction = (a: any, b: any, column: string, index: number, order: boolean) => {
    const aSegmentInt = parseInt(a[column+app_state.columnNameSeparator+index]);
    const bSegmentInt = parseInt(b[column+app_state.columnNameSeparator+index]);
    return valuesToResultNumber(aSegmentInt, bSegmentInt, order);
}

export const sortBytes: TableSortFunction = (a: any, b: any, column: string, index: number, order: boolean) => {
    const sizes = ['Bytes', 'KB', 'MB', 'GB', 'TB', 'PB', 'EB', 'ZB', 'YB'];
    const [aValue, aUnit] = a[column+app_state.columnNameSeparator+index].split(" ");
    const [bValue, bUnit] = b[column+app_state.columnNameSeparator+index].split(" ");
    const aUnitIndex = sizes.indexOf(aUnit);
    const bUnitIndex = sizes.indexOf(bUnit);

    if (sizes.indexOf(aUnit) === sizes.indexOf(bUnit)) {
        return valuesToResultNumber(parseFloat(aValue), parseFloat(bValue), order);
    } else {
        return valuesToResultNumber(aUnitIndex, bUnitIndex, order);
    }
}

export const sortCellValue: TableSortFunction = (a: any, b: any, column: string, index: number, order: boolean) => {
    const aValue = normalizeCellValue(getCellValue(a, column, index));
    const bValue = normalizeCellValue(getCellValue(b, column, index));
    return valuesToResultNumber(aValue, bValue, order);
}

```

### Core Architecture Module: `pinot-controller/src/main/resources/app/utils/TimeseriesUtils.ts`
```
/**
 * Licensed to the Apache Software Foundation (ASF) under one
 * or more contributor license agreements.  See the NOTICE file
 * distributed with this work for additional information
 * regarding copyright ownership.  The ASF licenses this file
 * to you under the Apache License, Version 2.0 (the
 * "License"); you may not use this file except in compliance
 * with the License.  You may obtain a copy of the License at
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing,
 * software distributed under the License is distributed on an
 * "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
 * KIND, either express or implied.  See the License for the
 * specific language governing permissions and limitations
 * under the License.
 */

import { ChartSeries, ChartDataPoint, MetricStats } from 'Models';

// Define proper types for API responses
interface BrokerResponse {
  resultTable?: {
    dataSchema: {
      columnNames: string[];
      columnDataTypes: string[];
    };
    rows: any[][];
  };
  exceptions?: any[];
  error?: string;
}

/**
 * Parse broker timeseries response directly to ChartSeries
 */
export const parseTimeseriesResponse = (brokerResponse: BrokerResponse): ChartSeries[] => {
  if (!brokerResponse?.resultTable?.dataSchema) {
    return [];
  }

  const { columnNames } = brokerResponse.resultTable.dataSchema;
  const rows = brokerResponse.resultTable.rows || [];

  const tsIdx = columnNames.indexOf('ts');
  const valuesIdx = columnNames.indexOf('values');
  const nameIdx = columnNames.indexOf('__name__');

  if (tsIdx === -1 || valuesIdx === -1 || nameIdx === -1) {
    return [];
  }

  return rows
    .filter(row => row != null)
    .map(row => {
      const timestamps = parseArray(row[tsIdx]);
      const values = parseArray(row[valuesIdx]);
      const metric: Record<string, string> = { __name__: String(row[nameIdx] || '') };

      // Add tag columns
      columnNames.forEach((col, idx) => {
        if (col !== 'ts' && col !== 'values' && col !== '__name__' && row[idx] != null) {
          metric[col] = String(row[idx]);
        }
      });

      // Create data points directly
      const dataPoints: ChartDataPoint[] = [];
      const len = Math.min(timestamps.length, values.length);
      for (let i = 0; i < len; i++) {
        const ts = timestamps[i];
        const val = values[i];
        const tsSeconds = ts > 1e12 ? Math.floor(ts / 1000) : ts;
        dataPoints.push({
          timestamp: tsSeconds * 1000, // Convert to milliseconds for chart
          value: val == null ? 0 : val,
          formattedTime: new Date(tsSeconds * 1000).toLocaleString()
        });
      }

      const stats = calculateMetricStats(dataPoints);
      const seriesName = formatSeriesName(metric);

      return {
        name: seriesName,
        data: dataPoints,
        stats
      };
    });
};

/**
 * Helper function to parse array data from broker response
 */
const parseArray = (data: any): number[] => {
  if (Array.isArray(data)) {
    return data.map(v => v == null ? null as any : (typeof v === 'number' ? v : parseFloat(String(v))));
  }
  if (typeof data === 'string') {
    try {
      const parsed = JSON.parse(data);
      if (Array.isArray(parsed)) return parseArray(parsed);
    } catch (e) { /* ignore */ }
  }
  return [];
};

/**
 * Calculate statistics for a metric series
 */
export const calculateMetricStats = (dataPoints: ChartDataPoint[]): MetricStats => {
  if (dataPoints.length === 0) {
    return {
      min: NaN,
      max: NaN,
      avg: NaN,
      sum: NaN,
      count: 0,
      firstValue: NaN,
      lastValue: NaN
    };
  }

  // Filter out null/undefined values and check if we have any valid values
  const validValues = dataPoints
    .map(dp => dp.value)
    .filter(val => val !== null && val !== undefined && !isNaN(val));

  if (validValues.length === 0) {
    return {
      min: NaN,
      max: NaN,
      avg: NaN,
      sum: NaN,
      count: 0,
      firstValue: NaN,
      lastValue: NaN
    };
  }

  const sum = validValues.reduce((acc, val) => acc + val, 0);
  const avg = sum / validValues.length;
  const min = Math.min(...validValues);
  const max = Math.max(...validValues);

  // Find first and last valid values
  const firstValidIndex = dataPoints.findIndex(dp => dp.value !== null && dp.value !== undefined && !isNaN(dp.value));
  const lastValidIndex = dataPoints.length - 1 - dataPoints.slice().reverse().findIndex(dp => dp.value !== null && dp.value !== undefined && !isNaN(dp.value));

  const firstValue = firstValidIndex >= 0 ? dataPoints[firstValidIndex].value : NaN;
  const lastValue = lastValidIndex >= 0 ? dataPoints[lastValidIndex].value : NaN;

  return {
    min,
    max,
    avg,
    sum,
    count: validValues.length,
    firstValue,
    lastValue
  };
};

/**
 * Format series name from metric labels
 */
export const formatSeriesName = (metric: Record<string, string>): string => {
  if (!metric || Object.keys(metric).length === 0) {
    return 'Unknown Metric';
  }

  // Try to find a meaningful name from common label patterns
  const name = metric.__name__ || metric.name || metric.metric || metric.job || metric.instance;

  if (name) {
    // Add additional context if available, but exclude the main metric name
    const additionalLabels = Object.entries(metric)
      .filter(([key]) => !['__name__', 'name', 'metric', 'job', 'instance'].includes(key))
      .map(([key, value]) => `${key}="${value}"`)
      .join(', ');

    // Return just the name without the {} wrapper
    return name;
  }

  // Fallback to just the first label without {}
  const firstLabel = Object.entries(metric)[0];
  return firstLabel ? firstLabel[0] : 'Unknown Metric';
};

/**
 * Check if response is in Broker compatible format
 */
export const isBrokerFormat = (response: any): boolean => {
  return response?.resultTable?.dataSchema && Array.isArray(response.resultTable.rows);
};

/**
 * Get time range from data points
 */
export const getTimeRange = (dataPoints: ChartDataPoint[]): { start: number; end: number } => {
  if (dataPoints.length === 0) {
    return { start: 0, end: 0 };
  }

  const timestamps = dataPoints.map(dp => dp.timestamp);
  return {
    start: Math.min(...timestamps),
    end: Math.max(...timestamps)
  };
};

```

### Core Architecture Module: `pinot-controller/src/main/resources/app/utils/TimezoneUtils.ts`
```
/**
 * Licensed to the Apache Software Foundation (ASF) under one
 * or more contributor license agreements.  See the NOTICE file
 * distributed with this work for additional information
 * regarding copyright ownership.  The ASF licenses this file
 * to you under the Apache License, Version 2.0 (the
 * "License"); you may not use this file except in compliance
 * with the License.  You may obtain a copy of the License at
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing,
 * software distributed under the License is distributed on an
 * "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
 * KIND, either express or implied.  See the License for the
 * specific language governing permissions and limitations
 * under the License.
 */

import moment from 'moment';
import 'moment-timezone';

// Default timezone fallback (single source of truth)
export const DEFAULT_TIMEZONE_FALLBACK = 'UTC';
// Default timezone
export const DEFAULT_TIMEZONE = Intl.DateTimeFormat().resolvedOptions().timeZone || DEFAULT_TIMEZONE_FALLBACK;

// Standardized timezones using 3-letter zone IDs with location information
// Each timezone has only one representation, sorted by UTC offset
export const STANDARD_TIMEZONES = [
  // UTC-12 to UTC-1
  { value: 'BIT(Pacific/Baker)', label: 'BIT (UTC-12)' },
  { value: 'SST(Pacific/Samoa)', label: 'SST (UTC-11)' },
  { value: 'HST(Pacific/Honolulu)', label: 'HST (UTC-10)' },
  { value: 'HAST(America/Adak)', label: 'HAST (UTC-10)' },
  { value: 'AKST(America/Anchorage)', label: 'AKST (UTC-9)' },
  { value: 'HADT(America/Adak)', label: 'HADT (UTC-9)' },
  { value: 'PST(America/Los_Angeles)', label: 'PST (UTC-8)' },
  { value: 'AKDT(America/Anchorage)', label: 'AKDT (UTC-8)' },
  { value: 'MST(America/Denver)', label: 'MST (UTC-7)' },
  { value: 'PDT(America/Los_Angeles)', label: 'PDT (UTC-7)' },
  { value: 'CST(America/Chicago)', label: 'CST (UTC-6)' },
  { value: 'MDT(America/Denver)', label: 'MDT (UTC-6)' },
  { value: 'EST(America/New_York)', label: 'EST (UTC-5)' },
  { value: 'CDT(America/Chicago)', label: 'CDT (UTC-5)' },
  { value: 'COT(America/Bogota)', label: 'COT (UTC-5)' },
  { value: 'PET(America/Lima)', label: 'PET (UTC-5)' },
  { value: 'AST(America/Puerto_Rico)', label: 'AST (UTC-4)' },
  { value: 'EDT(America/New_York)', label: 'EDT (UTC-4)' },
  { value: 'VET(America/Caracas)', label: 'VET (UTC-4)' },
  { value: 'BOT(America/La_Paz)', label: 'BOT (UTC-4)' },
  { value: 'ART(America/Argentina/Buenos_Aires)', label: 'ART (UTC-3)' },
  { value: 'BRT(America/Sao_Paulo)', label: 'BRT (UTC-3)' },
  { value: 'UYT(America/Montevideo)', label: 'UYT (UTC-3)' },
  { value: 'GFT(America/Cayenne)', label: 'GFT (UTC-3)' },
  { value: 'FNT(America/Noronha)', label: 'FNT (UTC-2)' },
  { value: 'AZOT(Atlantic/Azores)', label: 'AZOT (UTC-1)' },
  { value: 'CVT(Atlantic/Cape_Verde)', label: 'CVT (UTC-1)' },

  // UTC+0
  { value: 'UTC', label: 'UTC (UTC+0)' },
  { value: 'GMT', label: 'GMT (UTC+0)' },
  { value: 'WET(Europe/London)', label: 'WET (UTC+0)' },

  // UTC+1 to UTC+3
  { value: 'CET(Europe/Paris)', label: 'CET (UTC+1)' },
  { value: 'WEST(Europe/London)', label: 'WEST (UTC+1)' },
  { value: 'BST(Europe/London)', label: 'BST (UTC+1)' },
  { value: 'WAT(Africa/Lagos)', label: 'WAT (UTC+1)' },
  { value: 'CAT(Africa/Harare)', label: 'CAT (UTC+2)' },
  { value: 'CEST(Europe/Paris)', label: 'CEST (UTC+2)' },
  { value: 'EET(Europe/Athens)', label: 'EET (UTC+2)' },
  { value: 'SAST(Africa/Johannesburg)', label: 'SAST (UTC+2)' },
  { value: 'IST(Asia/Jerusalem)', label: 'IST (UTC+2)' },
  { value: 'EAT(Africa/Nairobi)', label: 'EAT (UTC+3)' },
  { value: 'EEST(Europe/Athens)', label: 'EEST (UTC+3)' },
  { value: 'MSK(Europe/Moscow)', label: 'MSK (UTC+3)' },
  { value: 'AST(Asia/Riyadh)', label: 'AST (UTC+3)' },

  // UTC+4 to UTC+6
  { value: 'GST(Asia/Dubai)', label: 'GST (UTC+4)' },
  { value: 'AMT(Asia/Yerevan)', label: 'AMT (UTC+4)' },
  { value: 'AZT(Asia/Baku)', label: 'AZT (UTC+4)' },
  { value: 'PKT(Asia/Karachi)', label: 'PKT (UTC+5)' },
  { value: 'UZT(Asia/Tashkent)', label: 'UZT (UTC+5)' },
  { value: 'YEKT(Asia/Yekaterinburg)', label: 'YEKT (UTC+5)' },
  { value: 'IST(Asia/Kolkata)', label: 'IST (UTC+5:30)' },
  { value: 'NPT(Asia/Kathmandu)', label: 'NPT (UTC+5:45)' },
  { value: 'BST(Asia/Dhaka)', label: 'BST (UTC+6)' },
  { value: 'BDT(Asia/Dhaka)', label: 'BDT (UTC+6)' },
  { value: 'BTT(Asia/Thimphu)', label: 'BTT (UTC+6)' },

  // UTC+7 to UTC+9
  { value: 'ICT(Asia/Bangkok)', label: 'ICT (UTC+7)' },
  { value: 'WIB(Asia/Jakarta)', label: 'WIB (UTC+7)' },
  { value: 'KRAT(Asia/Krasnoyarsk)', label: 'KRAT (UTC+7)' },
  { value: 'CST(Asia/Shanghai)', label: 'CST (UTC+8)' },
  { value: 'SGT(Asia/Singapore)', label: 'SGT (UTC+8)' },
  { value: 'HKT(Asia/Hong_Kong)', label: 'HKT (UTC+8)' },
  { value: 'MYT(Asia/Kuala_Lumpur)', label: 'MYT (UTC+8)' },
  { value: 'WITA(Asia/Makassar)', label: 'WITA (UTC+8)' },
  { value: 'IRKT(Asia/Irkutsk)', label: 'IRKT (UTC+8)' },
  { value: 'JST(Asia/Tokyo)', label: 'JST (UTC+9)' },
  { value: 'KST(Asia/Seoul)', label: 'KST (UTC+9)' },
  { value: 'WIT(Asia/Jayapura)', label: 'WIT (UTC+9)' },
  { value: 'YAKT(Asia/Yakutsk)', label: 'YAKT (UTC+9)' },

  // UTC+9:30 to UTC+12
  { value: 'ACST(Australia/Adelaide)', label: 'ACST (UTC+9:30)' },
  { value: 'AEST(Australia/Sydney)', label: 'AEST (UTC+10)' },
  { value: 'AEDT(Australia/Sydney)', label: 'AEDT (UTC+11)' },
  { value: 'SBT(Pacific/Guadalcanal)', label: 'SBT (UTC+11)' },
  { value: 'NCT(Pacific/Noumea)', label: 'NCT (UTC+11)' },
  { value: 'VUT(Pacific/Efate)', label: 'VUT (UTC+11)' },
  { value: 'NZST(Pacific/Auckland)', label: 'NZST (UTC+12)' },
  { value: 'FJT(Pacific/Fiji)', label: 'FJT (UTC+12)' },
  { value: 'TVT(Pacific/Funafuti)', label: 'TVT (UTC+12)' },
  { value: 'NZDT(Pacific/Auckland)', label: 'NZDT (UTC+13)' },
  { value: 'TOT(Pacific/Tongatapu)', label: 'TOT (UTC+13)' },
  { value: 'LINT(Pacific/Kiritimati)', label: 'LINT (UTC+14)' },
];

// Legacy support - map common location-based timezones to standardized format
const TIMEZONE_MAPPING: Record<string, string> = {
  // US Timezones
  'America/New_York': 'EST(America/New_York)',
  'America/Chicago': 'CST(America/Chicago)',
  'America/Denver': 'MST(America/Denver)',
  'America/Los_Angeles': 'PST(America/Los_Angeles)',
  'America/Anchorage': 'AKST(America/Anchorage)',
  'America/Adak': 'HAST(America/Adak)',
  'Pacific/Honolulu': 'HST(Pacific/Honolulu)',
  'America/Puerto_Rico': 'AST(America/Puerto_Rico)',

  // South American Timezones
  'America/Sao_Paulo': 'BRT(America/Sao_Paulo)',
  'America/Noronha': 'FNT(America/Noronha)',
  'America/Argentina/Buenos_Aires': 'ART(America/Argentina/Buenos_Aires)',
  'America/Montevideo': 'UYT(America/Montevideo)',
  'America/Cayenne': 'GFT(America/Cayenne)',
  'America/Bogota': 'COT(America/Bogota)',
  'America/Lima': 'PET(America/Lima)',
  'America/Caracas': 'VET(America/Caracas)',
  'America/La_Paz': 'BOT(America/La_Paz)',

  // Atlantic Timezones
  'Atlantic/Azores': 'AZOT(Atlantic/Azores)',
  'Atlantic/Cape_Verde': 'CVT(Atlantic/Cape_Verde)',

  // African Timezones
  'Africa/Lagos': 'WAT(Africa/Lagos)',
  'Africa/Harare': 'CAT(Africa/Harare)',
  'Africa/Johannesburg': 'SAST(Africa/Johannesburg)',
  'Africa/Nairobi': 'EAT(Africa/Nairobi)',

  // European Timezones
  'Europe/London': 'WET(Europe/London)',
  'Europe/Paris': 'CET(Europe/Paris)',
  'Europe/Berlin': 'CET(Europe/Paris)',
  'Europe/Athens': 'EET(Europe/Athens)',
  'Europe/Moscow': 'MSK(Europe/Moscow)',

  // Middle Eastern Timezones
  'Asia/Jerusalem': 'IST(Asia/Jerusalem)',
  'Asia/Riyadh': 'AST(Asia/Riyadh)',
  'Asia/Dubai': 'GST(Asia/Dubai)',

  // Central Asian Timezones
  'Asia/Yerevan': 'AMT(Asia/Yerevan)',
  'Asia/Baku': 'AZT(Asia/Baku)',
  'Asia/Karachi': 'PKT(Asia/Karachi)',
  'Asia/Tashkent': 'UZT(Asia/Tashkent)',
  'Asia/Yekaterinburg': 'YEKT(Asia/Yekaterinburg)',
  'Asia/Kolkata': 'IST(Asia/Kolkata)',
  'Asia/Kathmandu': 'NPT(Asia/Kathmandu)',
  'Asia/Dhaka': 'BDT(Asia/Dhaka)',
  'Asia/Thimphu': 'BTT(Asia/Thimphu)',

  // Southeast Asian Timezones
  'Asia/Bangkok': 'ICT(Asia/Bangkok)',
  'Asia/Jakarta': 'WIB(Asia/Jakarta)',
  'Asia/Makassar': 'WITA(Asia/Makassar)',
  'Asia/Jayapura': 'WIT(Asia/Jayapura)',
  'Asia/Krasnoyarsk': 'KRAT(Asia/Krasnoyarsk)',
  'Asia/Irkutsk': 'IRKT(Asia/Irkutsk)',
  'Asia/Yakutsk': 'YAKT(Asia/Yakutsk)',

  // East Asian Timezones
  'Asia/Shanghai': 'CST(Asia/Shanghai)',
  'Asia/Singapore': 'SGT(Asia/Singapore)',
  'Asia/Hong_Kong': 'HKT(Asia/Hong_Kong)',
  'Asia/Kuala_Lumpur': 'MYT(Asia/Kuala_Lumpur)',
  'Asia/Tokyo': 'JST(Asia/Tokyo)',
  'Asia/Seoul': 'KST(Asia/Seoul)',

  // Pacific Timezones
  'Pacific/Baker': 'BIT(Pacific/Baker)',
  'Pacific/Samoa': 'SST(Pacific/Samoa)',
  'Pacific/Guadalcanal': 'SBT(Pacific/Guadalcanal)',
  'Pacific/Noumea': 'NCT(Pacific/Noumea)',
  'Pacific/Efate': 'VUT(Pacific/Efate)',
  'Pacific/Auckland': 'NZST(Pacific/Auckland)',
  'Pacific/Fiji': 'FJT(Pacific/Fiji)',
  'Pacific/Funafuti': 'TVT(Pacific/Funafuti)',
  'Pacific/Tongatapu': 'TOT(Pacific/Tongatapu)',
  'Pacific/Kiritimati': 'LINT(Pacific/Kiritimati)',

  // Australian Timezones
  'Australia/Sydney': 'AEST(Australia/Sydney)',
  'Australia/Adelaide': 'ACST(Australia/Adelaide)',
  'Australia/Perth': 'CST(Asia/Shanghai)',

  // Common Timezone Abbreviations
  'EST': 'EST(America/New_York)',
  'CST': 'CST(America/Chicago)',
  'MST': 'MST(America/Denver)',
  'PST': 'PST(America/Los_Angeles)',
  'EDT': 'EDT(America/New_York)',
  'CDT': 'CDT(America/Chicago)',
  'MDT': 'MDT(America/Denver)',
  'PDT': 'PDT(America/Los_Angeles)',
  'AKST': 'AKST(America/Anchorage)',
  'AKDT': 'AKDT(America/Anchorage)',
  'HAST': 'HAST(America/Adak)',
  'HADT': 'HADT(America/Adak)',
  'HST': 'HST(Pacific/Honolulu)',
  'SST': 'SST(Pacific/Samoa)',
  'AST': 'AST(America/Puerto_Rico)',
  'WET': 'WET(Europe/London)',
  'WEST': 'WEST(Europe/London)',
  'BST': 'BST(Europ
```

### Core Architecture Module: `pinot-controller/src/main/resources/app/utils/Utils.tsx`
```
/* eslint-disable no-nested-ternary */
/**
 * Licensed to the Apache Software Foundation (ASF) under one
 * or more contributor license agreements.  See the NOTICE file
 * distributed with this work for additional information
 * regarding copyright ownership.  The ASF licenses this file
 * to you under the Apache License, Version 2.0 (the
 * "License"); you may not use this file except in compliance
 * with the License.  You may obtain a copy of the License at
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing,
 * software distributed under the License is distributed on an
 * "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
 * KIND, either express or implied.  See the License for the
 * specific language governing permissions and limitations
 * under the License.
 */

import React from 'react';
import ReactDiffViewer, {DiffMethod} from 'react-diff-viewer';
import { map, isEqual, findIndex, findLast } from 'lodash';
import app_state from '../app_state';
import {
  DISPLAY_SEGMENT_STATUS, InstanceType,
  MapRecord,
  PinotTableDetails,
  SEGMENT_STATUS,
  SegmentStatus,
  TableData,
} from 'Models';
import Loading from '../components/Loading';
import moment from "moment";
import {RebalanceServerOption} from "../components/Homepage/Operations/RebalanceServer/RebalanceServerOptions";
import { formatTimeInTimezone } from './TimezoneUtils';

const getRebalanceConfigValue = (
    rebalanceConfig: { [optionName: string]: string | boolean | number },
    option: RebalanceServerOption
) => {
  return (
      Object.keys(rebalanceConfig).includes(option.name) ? rebalanceConfig[option.name] : option.defaultValue
  );
}

const sortArray = function (sortingArr, keyName, ascendingFlag) {
  if (ascendingFlag) {
    return sortingArr.sort(function (a, b) {
      if (a[keyName] < b[keyName]) {
        return -1;
      }
      if (a[keyName] > b[keyName]) {
        return 1;
      }
      return 0;
    });
  }
  return sortingArr.sort(function (a, b) {
    if (b[keyName] < a[keyName]) {
      return -1;
    }
    if (b[keyName] > a[keyName]) {
      return 1;
    }
    return 0;
  });
};

const pinotTableDetailsFormat = (tableDetails: PinotTableDetails): Array<string | number | boolean | SegmentStatus | { customRenderer: JSX.Element }> => {
  return [
    tableDetails.name,
    tableDetails.estimated_size || Loading,
    tableDetails.reported_size || Loading,
    tableDetails.number_of_segments || Loading,
    tableDetails.segment_status || Loading
  ];
}

const pinotTableDetailsFromArray = (tableDetails: Array<string | number | boolean | MapRecord | SegmentStatus | { customRenderer: JSX.Element }>): PinotTableDetails => {
  return {
    name: tableDetails[0] as string,
    estimated_size: tableDetails[1] as string,
    reported_size: tableDetails[2] as string,
    number_of_segments: tableDetails[3] as string,
    segment_status: tableDetails[4] as any
  };
}

const tableFormat = (data: TableData, withColumnNameSeparator: boolean = true): Array<{ [key: string]: any }> => {
  const rows = data.records;
  const header = data.columns;

  const results: Array<{ [key: string]: any }> = [];
  rows.forEach((singleRow) => {
    const obj: { [key: string]: any } = {};
    singleRow.forEach((val: any, index: number) => {
      // The column name separator is added to avoid conflicts where 2 columns
      // have the same name. But for cases where we download the raw data, we
      // do not want the separate there.
      if (withColumnNameSeparator) {
        obj[header[index] + app_state.columnNameSeparator + index] = val;
      } else {
        obj[header[index]] = val;
      }
    });
    results.push(obj);
  });
  return results;
};

const getSegmentStatus = (idealStateObj, externalViewObj) => {
  const tableStatus = getDisplayTableStatus(idealStateObj, externalViewObj);
  const statusMismatchDiffComponent = (
    <ReactDiffViewer
      oldValue={JSON.stringify(idealStateObj, null, 2)}
      newValue={JSON.stringify(externalViewObj, null, 2)}
      splitView={true}
      showDiffOnly={true}
      leftTitle={"Ideal State"}
      rightTitle={"External View"}
      compareMethod={DiffMethod.WORDS}
    />
  );

  if(tableStatus === DISPLAY_SEGMENT_STATUS.BAD) {
    return ({
      value: tableStatus,
      tooltip: "One or more segments in this table are in bad state. Click the status to view more details.",
      component: statusMismatchDiffComponent,
    })
  }

  if(tableStatus === DISPLAY_SEGMENT_STATUS.UPDATING) {
    return ({
      value: tableStatus,
      tooltip: "One or more segments in this table are in updating state. Click the status to view more details.",
      component: statusMismatchDiffComponent,
    })
  }

  return ({
    value: tableStatus,
    tooltip: "All segments in this table are in good state.",
  });
};

const findNestedObj = (entireObj, keyToFind, valToFind) => {
  let foundObj;
  JSON.stringify(entireObj, (a, nestedValue) => {
    if (nestedValue && nestedValue[keyToFind] === valToFind) {
      foundObj = nestedValue;
    }
    return nestedValue;
  });
  return foundObj;
};

const generateCodeMirrorOptions = (array, type, modeType?) => {
  const arr = [];
  // eslint-disable-next-line no-shadow
  const nestedFields = (arrayList, type, level, oldObj?) => {
    map(arrayList, (a) => {
      const obj = {
        text: a.displayName || a.name || a,
        displayText: a.displayName || a.name || a,
        filterText: oldObj
          ? `${oldObj.filterText}.${a.displayName || a.name || a}`
          : a.displayName || a.name || a,
        render: (el, cm, data) => {},
        className:
          type === 'FUNCTION'
            ? 'codemirror-func'
            : type === 'SQL'
              ? 'codemirror-sql'
              : type === 'BINARY-OPERATORS'
                ? 'codemirror-Operators'
                : type === 'TABLE'
                  ? 'codemirror-table'
                  : 'codemirror-column'
      };
      obj[type === 'FUNCTION' ? 'returnType' : 'type'] =
        type === 'FUNCTION'
          ? a.returnType
          : type === 'SQL'
            ? 'SQL'
            : type === 'BINARY-OPERATORS'
              ? 'Binary Operators'
              : a.type;
      obj.render = (el, cm, data) => {
        codeMirrorOptionsTemplate(el, data);
      };

      if (oldObj === undefined) {
        arr.push(obj);
      } else {
        const index = findIndex(
          arr,
          (n) => n.filterText === oldObj.filterText
        );
        if (index !== -1) {
          const name = obj.displayText;
          if (modeType === 'sql') {
            obj.displayText = `${oldObj.displayText}.${name}`;
            obj.text = `${oldObj.text}.${name}`;
          } else {
            obj.displayText = name;
            obj.text = name;
          }
          obj.filterText = `${oldObj.text}.${name}`;
          if (arr[index].fields) {
            arr[index].fields.push(obj);
          } else {
            arr[index].fields = [];
            arr[index].fields.push(obj);
          }
        } else {
          const indexPath = getNestedObjPathFromList(arr, oldObj);
          if (indexPath && indexPath.length) {
            pushNestedObjectInArray(indexPath, obj, arr, modeType);
          }
        }
      }
      if (a.fields) {
        nestedFields(a.fields, type, level + 1, obj);
      }
    });
    return arr;
  };
  return nestedFields(array, type, 0);
};

const pushNestedObjectInArray = (pathArr, obj, targetList, modeType) => {
  const rollOverFields = (target) => {
    map(target, (list) => {
      if (pathArr === list.filterText) {
        if (modeType === 'sql') {
          obj.displayText = `${pathArr}.${obj.displayText}`;
          obj.text = `${pathArr}.${obj.text}`;
        } else {
          obj.displayText = obj.displayText;
          obj.text = obj.text;
        }
        obj.filterText = `${pathArr}.${obj.text}`;
        if (list.fields) {
          list.fields.push(obj);
        } else {
          list.fields = [];
          list.fields.push(obj);
        }
      } else if (list.fields) {
        rollOverFields(list.fields);
      }
    });
  };
  rollOverFields(targetList);
};

const getNestedObjPathFromList = (list, obj) => {
  const str = [];
  const recursiveFunc = (arr, level) => {
    map(arr, (a) => {
      if (a.fields) {
        str.push(a.filterText);
        recursiveFunc(a.fields, level + 1);
      } else if (obj.filterText === a.filterText) {
        str.push(a.filterText);
      }
    });
    return findLast(str);
  };
  return recursiveFunc(list, 0);
};

const codeMirrorOptionsTemplate = (el, data) => {
  const text = document.createElement('div');
  const fNameSpan = document.createElement('span');
  fNameSpan.setAttribute('class', 'funcText');
  fNameSpan.innerHTML = data.displayText;

  text.appendChild(fNameSpan);
  el.appendChild(text);

  // data.returnType is for UDF Function ||  data.type is for Fields
  if (data.returnType || data.type) {
    const returnTypetxt = document.createElement('div');
    returnTypetxt.setAttribute('class', 'fieldText');
    const content = data.returnType
      ? `Return Type: ${data.returnType}`
      : `Type: ${data.type}`;
    returnTypetxt.innerHTML = content;
    el.appendChild(returnTypetxt);
  }
};

const serialize = (obj: any, prefix?: any) => {
  let str = [], p;
  for (p in obj) {
    if (Object.prototype.hasOwnProperty.call(obj, p)) {
      var k = prefix ? prefix + "[" + p + "]" : p,
        v = obj[p];
      str.push((v !== null && typeof v === "object") ?
        serialize(v, k) :
        encodeURIComponent(k) + "=" + encodeURIComponent(v));
    }
  }
  return str.join("&");
};

const navigateToPreviousPage = (location, popTwice) => {
  const hasharr = location.pathname.split('/');
  hasharr.pop();
  if(popTwice){
    hasharr.pop();
  }
  return hasharr.join('/');
};

const syncTableSchemaData = (data, showFieldType) => {
  const dimensionFields = data.dimensionF
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #20629** (2026-12-19): **Use UTF-8 for byte reads of OPEN_STRUCT keys planned as strings**
  *Symptoms*: Follow-up to [#20605](https://github.com/apache/pinot/pull/20605#discussion_r4983821429). Missing keys now return `6e756c6c` (UTF-8 `null`) on both INT and STRING segments. All 50 focused tests passed.  ## How to reproduce With null handling off, run `SELECT bytesToHex(v['k']) FROM d` in MSE on two segments starting with `{"k":22}` and `{"k":"test"}`. Add `{"other":1}` to both. Before the fix, only the INT segment returned empty bytes for that row.
  **Post-Mortem & Fix Analysis**:
  > ## [Codecov](https://app.codecov.io/gh/apache/pinot/pull/20629?dropdown=coverage&src=pr&el=h1&utm_medium=referral&utm_source=github&utm_content=comment&utm_campaign=pr+comments&utm_term=apache) Report :x: Patch coverage is `0%` with `4 lines` in your changes missing coverage. Please review. :white_check_mark: Project coverage is 32.21%. Comparing base ([`7adbd0b`](https://app.codecov.io/gh/apache/pinot/commit/7adbd0b856018433fa26d6901e33da9456e4b169?dropdown=coverage&el=desc&utm_medium=referral&utm_source=github&utm_content=comment&utm_campaign=pr+comments&utm_term=apache)) to head ([`8abd783`](https://app.codecov.io/gh/apache/pinot/commit/8abd78368aef1b43967e2de2c373453ffdcff810?dropdown=coverage&el=desc&utm_medium=referral&utm_source=github&utm_content=comment&utm_campaign=pr+comments&utm_term=apache)).  | [Files with missing lines](https://app.codecov.io/gh/apache/pinot/pull/20629?dropdown=coverage&src=pr&el=tree&utm_medium=referral&utm_source=github&utm_content=comment&utm_campaign

- **Issue #20628** (2026-12-19): **Keep text index doc ids aligned when Lucene rejects a document**
  *Symptoms*: ## Summary  A text index takes the next doc id for each document it is given, and its readers map every Lucene document back to that doc id. A document Lucene rejects for a term over its 32,766-byte limit has no live document in the index, which broke three things: - The searchable count of `RealtimeLuceneTextIndex` is its searcher's `maxDoc()`. Depending on its internal state, Lucene keeps a rejected document as a deleted one or not at all, and each one it does not keep left the count one short, so `TEXT_MATCH` and its negation left out that many of the newest documents of a consuming segment. - The consuming segment keeps such a row, but sealing it rebuilds the index from the row's value and fails on it again, so the segment cannot commit. An offline build, or adding the index on reload, fails the same way. - A failed add to the multi-column text index escaped `MutableSegmentImpl.index()`, so the row was dropped while the index had already taken its doc id. Every later row of the index was one doc id ahead of the segment, and `TEXT_MATCH` returned the wrong rows.  ### Change - `LuceneTextIndexCreator` and `MultiColumnLuceneTextIndexCreator` take the doc id before they build the document and, when Lucene rejects it for a term over the limit, add a document that holds only the doc id and no text in its place. Lucene reports that rejection as an `IllegalArgumentException` caused by `BytesRefHash.MaxBytesLengthExceededException`. Any other failure to add a document is rethrown 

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

### Incident Patch 1: `ff9de9ea` (2026-12-18)
**Commit Message**: Fix casting an OPEN_STRUCT key for rows without the key (#20605)

* Fix casting an OPEN_STRUCT key for rows without the key

The multi-stage engine plans an undeclared OPEN_STRUCT key as STRING, and a
numeric predicate such as `v['k'] = 100` reads it back as INT. With null
handling disabled, a row without the key failed that read in two ways:

- In a segment that stores the key as another type (e.g. INT), the row took
  the planned STRING default "null" and converted it to INT, which threw
  "Cannot convert INT key 'k' to STRING".
- In a segment that stores the key as STRING, or lacks it (an all-null STRING
  key), the INT read went straight to the STRING value source and parsed "null".

A missing row read as another type now converts the planned default as before,
so declared defaults are kept (a LONG key declared with default -7 still reads
-7.0 as DOUBLE). A STRING or STRING_ARRAY key without a custom default stores
the placeholder "null", which cannot be read as a number or bytes; such a row
reads the read type's own default instead. An array read as a scalar still
fails.

A numeric read of a key planned and stored as STRING now converts per row, as
for a key stored as another 

**File**: `pinot-core/src/main/java/org/apache/pinot/core/common/DataBlockCache.java` (modified, +94/-14)
```diff
@@ -115,7 +115,12 @@ public int[] getIntValuesForSVColumn(String column) {
         intValues = new int[_length];
         putValues(FieldSpec.DataType.INT, column, intValues);
       }
-      _dataFetcher.fetchIntValues(column, _docIds, _length, intValues);
+      try {
+        _dataFetcher.fetchIntValues(column, _docIds, _length, intValues);
+      } catch (RuntimeException e) {
+        unmarkLoaded(FieldSpec.DataType.INT, column);
+        throw e;
+      }
     }
     return intValues;
   }
@@ -131,7 +136,12 @@ public long[] getLongValuesForSVColumn(String column) {
         longValues = new long[_length];
         putValues(FieldSpec.DataType.LONG, column, longValues);
       }
-      _dataFetcher.fetchLongValues(column, _docIds, _length, longValues);
+      try {
+        _dataFetcher.fetchLongValues(column, _docIds, _length, longValues);
+      } catch (RuntimeException e) {
+        unmarkLoaded(FieldSpec.DataType.LONG, column);
+        throw e;
+      }
     }
     return longValues;
   }
@@ -147,7 +157,12 @@ public float[] getFloatValuesForSVColumn(String column) {
         floatValues = new float[_length];
         putValues(FieldSpec.DataType.FLOAT, column, floatValues);
       }
-      _dataFetcher.fetchFloatValues(column, _docIds, _length, floatValues);
+      try {
+        _dataFetcher.fetchFloatValues(column, _docIds, _length, floatValues);
+      } catch (RuntimeException e) {
+        unmarkLoaded(FieldSpec.DataType.FLOAT, column);
+        throw e;
+      }
     }
     return floatValues;
   }
@@ -163,7 +178,12 @@ public double[] getDoubleValuesForSVColumn(String column) {
         doubleValues = new double[_length];
         putValues(FieldSpec.DataType.DOUBLE, column, doubleValues);
       }
-      _dataFetcher.fetchDoubleValues(column, _docIds, _length, doubleValues);
+      try {
+        _dataFetcher.fetchDoubleValues(column, _docIds, _length, doubleValues);
+      } catch (RuntimeException e) {
+        unmarkLoaded(FieldSpec.DataType.DOUBLE, column);
+        throw e;
+      }
     }
     return doubleValues;
   }
@@ -179,7 +199,12 @@ public BigDecimal[] getBigDecimalValuesForSVColumn(String column) {
         bigDecimalValues = new BigDecimal[_length];
         putValues(FieldSpec.DataType.BIG_DECIMAL, column, bigDecimalValues);
       }
-      _dataFetcher.fetchBigDecimalValues(column, _docIds, _length, bigDecimalValues);
+      try {
+        _dataFetcher.fetchBigDecimalValues(column, _docIds, _length, bigDecimalValues);
+      } catch (RuntimeException e) {
+        unmarkLoaded(FieldSpec.DataType.BIG_DECIMAL, column);
+        throw e;
+      }
     }
     return bigDecimalValues;
   }
@@ -195,7 +220,12 @@ public String[] getStringValuesForSVColumn(String column) {
         stringValues = new String[_length];
         putValues(FieldSpec.DataType.STRING, column, stringValues);
       }
-      _dataFetcher.fetchStringValues(column, _docIds, _length, stringValues);
+      try {
+        _dataFetcher.fetchStringValues(column, _docIds, _length, stringValues);
+      } catch (RuntimeException e) {
+        unmarkLoaded(FieldSpec.DataType.STRING, column);
+        throw e;
+      }
     }
     return stringValues;
   }
@@ -211,7 +241,12 @@ public byte[][] getBytesValuesForSVColumn(String column) {
         bytesValues = new byte[_length][];
         putValues(FieldSpec.DataType.BYTES, column, bytesValues);
       }
-      _dataFetcher.fetchBytesValues(column, _docIds, _length, bytesValues);
+      try {
+        _dataFetcher.fetchBytesValues(column, _docIds, _length, bytesValues);
+      } catch (RuntimeException e) {
+        unmarkLoaded(FieldSpec.DataType.BYTES, column);
+        throw e;
+      }
     }
     return bytesValues;
   }
@@ -266,7 +301,12 @@ public int[][] getIntValuesForMVColumn(String column) {
         intValues = new int[_length][];
         putValues(FieldSpec.DataType.INT, column, intValues);
       }
-      _dataFetcher.fetchIntValues(column, _docIds, _length, intValues);
+      try {
+        _dataFetcher.fetchIntValues(column, _docIds, _length, intValues);
+      } catch (RuntimeException e) {
+        unmarkLoaded(FieldSpec.DataType.INT, column);
+        throw e;
+      }
     }
     return intValues;
   }
@@ -282,7 +322,12 @@ public long[][] getLongValuesForMVColumn(String column) {
         longValues = new long[_length][];
         putValues(FieldSpec.DataType.LONG, column, longValues);
       }
-      _dataFetcher.fetchLongValues(column, _docIds, _length, longValues);
+      try {
+        _dataFetcher.fetchLongValues(column, _docIds, _length, longValues);
+      } catch (RuntimeException e) {
+        unmarkLoaded(FieldSpec.DataType.LONG, column);
+        throw e;
+      }
     }
     return longValues;
   }
@@ -298,7 +343,12 @@ public float[][] getFloatValuesForMVColumn(String column) {
         floatValues = new float[_length][];
         putValues(FieldSpec.DataType.FLOAT, column, floatValues);
       }
-      _dataFetcher.fetchFloatValues(col
```

**File**: `pinot-core/src/main/java/org/apache/pinot/core/operator/transform/function/ItemTransformFunction.java` (modified, +95/-41)
```diff
@@ -24,6 +24,8 @@
 import java.math.BigDecimal;
 import java.util.List;
 import java.util.Map;
+import java.util.Objects;
+import java.util.function.Function;
 import javax.annotation.Nullable;
 import org.apache.pinot.common.utils.DataSchema.ColumnDataType;
 import org.apache.pinot.core.common.BlockValSet;
@@ -55,10 +57,13 @@ public class ItemTransformFunction extends BaseTransformFunction {
   private TransformResultMetadata _resultMetadata;
   private boolean _perKeyNullsAvailable;
   private ColumnDataType _sourceType;
-  // Set only when a multi-stage plan needs a different type from this segment.
+  // The type a multi-stage plan gives the key. Set when it differs from this segment's, and for a STRING key planned
+  // as STRING, whose numeric reads must not parse the placeholder of rows without the key.
   @Nullable
   private ColumnDataType _targetType;
   private Object _defaultValue;
+  // Whether `_defaultValue` is the STRING placeholder "null" of a key without a custom default (every undeclared key).
+  private boolean _stringPlaceholderDefault;
 
   @Override
   public void init(List<TransformFunction> arguments, Map<String, ColumnContext> columnContextMap) {
@@ -104,12 +109,22 @@ private void initWithSchema(List<TransformFunction> arguments, Map<String, Colum
       String typeName = ((LiteralTransformFunction) arguments.get(2)).getStringLiteral();
       ColumnDataType targetType = ColumnDataType.valueOf(typeName);
       _sourceType = ColumnDataType.fromDataType(metadata.getDataType(), metadata.isSingleValue());
-      if (_sourceType != targetType) {
+      // A STRING key planned as STRING reads natively, but a numeric read (e.g. `CAST(v['k'] AS INT)` for an
+      // undeclared key, which plans as STRING) would parse the "null" stored in rows without the key. Such reads go
+      // through [#convertValues] too in a block with such a row (see [#read]); this segment includes keys absent
+      // from it, which read as all-null STRING.
+      boolean plannedString = _sourceType == targetType
+          && (targetType == ColumnDataType.STRING || targetType == ColumnDataType.STRING_ARRAY);
+      if (_sourceType != targetType || plannedString) {
         _targetType = targetType;
         FieldSpec parent =
             schema != null ? schema.getFieldSpecFor(column) : ((OpenStructDataSource) dataSource).getFieldSpec();
         FieldSpec child = parent instanceof ComplexFieldSpec complex ? complex.getChildFieldSpec(key) : null;
         _defaultValue = getDefaultValue(targetType, child);
+        _stringPlaceholderDefault = (targetType == ColumnDataType.STRING || targetType == ColumnDataType.STRING_ARRAY)
+            && Objects.deepEquals(_defaultValue, getDefaultValue(targetType, null));
+      }
+      if (_sourceType != targetType) {
         _resultMetadata = new TransformResultMetadata(targetType.toDataType(), !targetType.isArray(), false);
         return;
       }
@@ -123,6 +138,20 @@ private void initWithSchema(List<TransformFunction> arguments, Map<String, Colum
         new TransformResultMetadata(metadata.getDataType(), metadata.isSingleValue(), _dictionary != null);
   }
 
+  /// The value a row without the key reads as `readType`: the planned type's default, converted as a present value
+  /// would be. A STRING or STRING_ARRAY key without a custom default (every undeclared key) stores the placeholder
+  /// "null", which cannot be read as a number; such a row takes `readType`'s own default instead of failing the
+  /// query. Any other default that cannot convert, or an array read as a scalar, still fails as a present value
+  /// would.
+  private Object getMissingDefault(ColumnDataType readType)
+      throws JsonProcessingException {
+    boolean readAsString = readType == ColumnDataType.STRING || readType == ColumnDataType.STRING_ARRAY;
+    if (_stringPlaceholderDefault && !readAsString && (!_targetType.isArray() || readType.isArray())) {
+      return getDefaultValue(readType, null);
+    }
+    return convertValue(_defaultValue, _targetType, readType);
+  }
+
   /// OPEN_STRUCT stores the declared default (or the dimension default for an undeclared key) in absent rows.
   /// A missing multi-value field stores a single element containing that same default.
   private static Object getDefaultValue(ColumnDataType targetType, @Nullable FieldSpec child) {
@@ -142,16 +171,19 @@ private static Object getDefaultValue(ColumnDataType targetType, @Nullable Field
   }
 
   /// Reads the key in its native representation before converting it. In particular, asking a STRING dictionary
-  /// directly for numbers would parse even the placeholders of null rows. Matching segments never take this path.
-  private <T> T convertValues(ValueBlock block, ColumnDataType readType, Class<T> arrayClass) {
-    BlockValSet source = block.getBlockValueSet(_keyPath);
-    RowBasedBlockValueFetcher fetcher = new RowBasedBlockValueFetcher(new BlockValSet[]{source});
+  /// directly for numbers would
```

**File**: `pinot-core/src/test/java/org/apache/pinot/core/operator/blocks/ProjectionBlockOpenStructTest.java` (modified, +55/-0)
```diff
@@ -29,6 +29,10 @@
 import org.apache.pinot.core.common.BlockValSet;
 import org.apache.pinot.core.common.DataBlockCache;
 import org.apache.pinot.core.common.DataFetcher;
+import org.apache.pinot.core.operator.ColumnContext;
+import org.apache.pinot.core.operator.transform.function.IdentifierTransformFunction;
+import org.apache.pinot.core.operator.transform.function.ItemTransformFunction;
+import org.apache.pinot.core.operator.transform.function.LiteralTransformFunction;
 import org.apache.pinot.segment.local.indexsegment.immutable.ImmutableSegmentLoader;
 import org.apache.pinot.segment.local.segment.readers.GenericRowRecordReader;
 import org.apache.pinot.segment.local.segment.readers.PinotSegmentUtil;
@@ -50,6 +54,9 @@
 import org.apache.pinot.spi.utils.builder.TableConfigBuilder;
 import org.testng.annotations.Test;
 
+import static org.mockito.ArgumentMatchers.any;
+import static org.mockito.ArgumentMatchers.anyInt;
+import static org.mockito.Mockito.doCallRealMethod;
 import static org.mockito.Mockito.doReturn;
 import static org.mockito.Mockito.mock;
 import static org.mockito.Mockito.never;
@@ -129,6 +136,54 @@ public void testPerKeyDataSourceRegisteredOnFirstUse() {
     assertNotNull(projectionBlock.getBlockValueSet(new String[]{OPEN_STRUCT_COLUMN, KEY}));
   }
 
+  /// Two expressions over the same STRING key in one projection, read as INT: `CAST(m['k'] AS INT)` and
+  /// `CAST(m['k'] AS INT) > 0`. The first bulk read throws on the padded `" 100 "` and falls back to the conversion,
+  /// which trims. The cache had marked the column loaded before the fetch, so the partly filled array it kept was
+  /// handed to the second expression, which read `[0, 0]` and got the comparison wrong.
+  @Test
+  public void testAFailedNumericReadIsNotCachedForTheNextExpression() {
+    String[] values = {" 100 ", "1"};
+    ForwardIndexReader<?> forwardIndex = mock(ForwardIndexReader.class);
+    when(forwardIndex.isDictionaryEncoded()).thenReturn(false);
+    when(forwardIndex.isSingleValue()).thenReturn(true);
+    when(forwardIndex.getStoredType()).thenReturn(DataType.STRING);
+    when(forwardIndex.getString(anyInt(), any())).thenAnswer(invocation -> values[invocation.<Integer>getArgument(0)]);
+    doCallRealMethod().when(forwardIndex).readValuesSV(any(int[].class), anyInt(), any(int[].class), any());
+    doCallRealMethod().when(forwardIndex).readValuesSV(any(int[].class), anyInt(), any(String[].class), any());
+    DataSource keyDataSource = mock(DataSource.class);
+    doReturn(forwardIndex).when(keyDataSource).getForwardIndex();
+    DataSourceMetadata metadata = mock(DataSourceMetadata.class);
+    when(metadata.isSingleValue()).thenReturn(true);
+    when(metadata.getDataType()).thenReturn(DataType.STRING);
+    when(keyDataSource.getDataSourceMetadata()).thenReturn(metadata);
+    OpenStructDataSource openStructDataSource = mockOpenStructDataSource();
+    when(openStructDataSource.getDataSource(KEY)).thenReturn(keyDataSource);
+    Map<String, DataSource> dataSourceMap = new HashMap<>();
+    dataSourceMap.put(OPEN_STRUCT_COLUMN, openStructDataSource);
+    DataBlockCache dataBlockCache = new DataBlockCache(new DataFetcher(dataSourceMap, Map.of()));
+    dataBlockCache.initNewBlock(new int[]{0, 1}, 2);
+    ProjectionBlock projectionBlock = new ProjectionBlock(dataSourceMap, dataBlockCache);
+
+    // Planned as STRING, as the multi-stage engine plans a key the segment stores as STRING.
+    assertEquals(stringKeyReadAsInt(openStructDataSource).transformToIntValuesSV(projectionBlock), new int[]{100, 1});
+    assertEquals(stringKeyReadAsInt(openStructDataSource).transformToIntValuesSV(projectionBlock), new int[]{100, 1},
+        "the second expression over the key in this block");
+  }
+
+  private static ItemTransformFunction stringKeyReadAsInt(OpenStructDataSource openStructDataSource) {
+    IdentifierTransformFunction column = mock(IdentifierTransformFunction.class);
+    when(column.getColumnName()).thenReturn(OPEN_STRUCT_COLUMN);
+    LiteralTransformFunction key = mock(LiteralTransformFunction.class);
+    when(key.getStringLiteral()).thenReturn(KEY);
+    LiteralTransformFunction plannedType = mock(LiteralTransformFunction.class);
+    when(plannedType.getStringLiteral()).thenReturn("STRING");
+    ColumnContext columnContext = mock(ColumnContext.class);
+    when(columnContext.getDataSource()).thenReturn(openStructDataSource);
+    ItemTransformFunction function = new ItemTransformFunction();
+    function.init(List.of(column, key, plannedType), Map.of(OPEN_STRUCT_COLUMN, columnContext));
+    return function;
+  }
+
   /// ProjectionBlock re-resolves the per-key source on every block. Registration must be idempotent, otherwise each
   /// block orphans the displaced ColumnValueReader along with its off-heap reader context.
   @Test
```

**File**: `pinot-core/src/test/java/org/apache/pinot/core/operator/transform/function/ItemTransformFunctionScalarTypeTest.java` (modified, +229/-0)
```diff
@@ -19,9 +19,11 @@
 package org.apache.pinot.core.operator.transform.function;
 
 import java.math.BigDecimal;
+import java.nio.charset.StandardCharsets;
 import java.sql.Timestamp;
 import java.util.List;
 import java.util.Map;
+import org.apache.pinot.common.utils.DataSchema.ColumnDataType;
 import org.apache.pinot.core.common.BlockValSet;
 import org.apache.pinot.core.operator.ColumnContext;
 import org.apache.pinot.core.operator.blocks.ProjectionBlock;
@@ -45,8 +47,13 @@
 import static org.mockito.ArgumentMatchers.any;
 import static org.mockito.Mockito.doReturn;
 import static org.mockito.Mockito.mock;
+import static org.mockito.Mockito.never;
+import static org.mockito.Mockito.times;
+import static org.mockito.Mockito.verify;
 import static org.mockito.Mockito.when;
 import static org.testng.Assert.assertEquals;
+import static org.testng.Assert.assertSame;
+import static org.testng.Assert.assertThrows;
 
 
 /// A single-value OPEN_STRUCT key is read through whichever `transformTo*ValuesSV` matches its own type. The base
@@ -152,6 +159,228 @@ public void testMissingKeyUsesPlannedFieldDefaultWithNullHandlingDisabled() {
     assertEquals(fn.transformToLongValuesMV(_projectionBlock), new long[][]{{17}, {-7}});
   }
 
+  /// An undeclared key plans as STRING, so `v['k'] = 100` casts it back to INT. With null handling disabled, a row
+  /// without the key reads the INT default, as an INT column would, instead of failing to parse the STRING default.
+  @Test
+  public void testMissingKeyCastToAnotherTypeUsesThatTypesDefault() {
+    when(_keyMetadata.getDataType()).thenReturn(DataType.INT);
+    when(_columnContext.getDataSource()).thenReturn(_openStructDataSource);
+    when(_perKeyBlockValSet.getValueType()).thenReturn(DataType.INT);
+    when(_perKeyBlockValSet.isSingleValue()).thenReturn(true);
+    when(_perKeyBlockValSet.getIntValuesSV()).thenReturn(new int[]{100, Integer.MIN_VALUE});
+    when(_perKeyBlockValSet.getNullBitmap()).thenReturn(RoaringBitmap.bitmapOf(1));
+    when(_projectionBlock.getNumDocs()).thenReturn(2);
+    LiteralTransformFunction target = mock(LiteralTransformFunction.class);
+    when(target.getStringLiteral()).thenReturn("STRING");
+
+    ItemTransformFunction fn = new ItemTransformFunction();
+    fn.init(List.of(_identifierArg, _literalArg, target), Map.of(COLUMN, _columnContext));
+    assertEquals(fn.transformToIntValuesSV(_projectionBlock), new int[]{100, Integer.MIN_VALUE});
+    assertEquals(fn.transformToLongValuesSV(_projectionBlock), new long[]{100, Long.MIN_VALUE});
+    assertEquals(fn.transformToStringValuesSV(_projectionBlock), new String[]{"100", "null"});
+  }
+
+  /// A declared key keeps its declared default when read as a wider type: a missing row of a LONG key declared with
+  /// default -7 reads -7.0 as DOUBLE (e.g. under AVG), not the DOUBLE dimension default.
+  @Test
+  public void testMissingDeclaredKeyReadAsAnotherTypeKeepsItsDefault() {
+    when(_keyMetadata.getDataType()).thenReturn(DataType.STRING);
+    when(_columnContext.getDataSource()).thenReturn(_openStructDataSource);
+    when(_perKeyBlockValSet.getValueType()).thenReturn(DataType.STRING);
+    when(_perKeyBlockValSet.isSingleValue()).thenReturn(true);
+    when(_perKeyBlockValSet.getStringValuesSV()).thenReturn(new String[]{"17", "null"});
+    when(_perKeyBlockValSet.getNullBitmap()).thenReturn(RoaringBitmap.bitmapOf(1));
+    when(_projectionBlock.getNumDocs()).thenReturn(2);
+    LiteralTransformFunction target = mock(LiteralTransformFunction.class);
+    when(target.getStringLiteral()).thenReturn("LONG");
+    Schema schema = new Schema();
+    schema.addField(new ComplexFieldSpec(COLUMN, DataType.OPEN_STRUCT, true,
+        Map.of(KEY, new DimensionFieldSpec(KEY, DataType.LONG, true, -7L))));
+    QueryContext queryContext = mock(QueryContext.class);
+    when(queryContext.getSchema()).thenReturn(schema);
+
+    ItemTransformFunction fn = new ItemTransformFunction();
+    fn.init(List.of(_identifierArg, _literalArg, target), Map.of(COLUMN, _columnContext), queryContext);
+    assertEquals(fn.transformToDoubleValuesSV(_projectionBlock), new double[]{17, -7});
+    assertEquals(fn.transformToStringValuesSV(_projectionBlock), new String[]{"17", "-7"});
+  }
+
+  /// A segment that stores an undeclared key as STRING (or lacks it, which reads as all-null STRING) matches the
+  /// STRING plan, yet `v['k'] = 100` still reads it as INT: a missing row must not parse its "null" placeholder.
+  @Test
+  public void testMissingKeyInStringSegmentCastToNumber() {
+    when(_keyMetadata.getDataType()).thenReturn(DataType.STRING);
+    when(_columnContext.getDataSource()).thenReturn(_openStructDataSource);
+    when(_perKeyBlockValSet.getValueType()).thenReturn(DataType.STRING);
+    when(_perKeyBlockValSet.isSingleValue()).thenReturn(true);
+    when(_perKeyBlockValSet.getStringValuesSV()).thenReturn(new String[]{"100", "null"});
+    when(_perKeyBlockValSet.getIntValuesSV()).thenThrow(new Numbe
```

---

### Incident Patch 2: `bcf78af6` (2026-12-18)
**Commit Message**: fix(broker): handle DataTable deserialization errors without query timeouts (#19982)

**File**: `pinot-controller/src/main/resources/app/pages/Query.tsx` (modified, +1/-0)
```diff
@@ -187,6 +187,7 @@ const queryErrorCodeMap = {
   420: "BrokerInstanceMissingError",
   425: "BrokerRequestSend",
   427: "ServerNotResponding",
+  428: "DataTableDeserializationError",
   429: "TooManyRequests",
   430: "WorkloadBudgetExceededError",
   450: "InternalError",
```

**File**: `pinot-core/src/main/java/org/apache/pinot/core/transport/AsyncQueryResponse.java` (modified, +41/-17)
```diff
@@ -18,6 +18,7 @@
  */
 package org.apache.pinot.core.transport;
 
+import com.google.common.base.Preconditions;
 import io.netty.channel.Channel;
 import java.util.Map;
 import java.util.Set;
@@ -30,6 +31,7 @@
 import javax.annotation.concurrent.ThreadSafe;
 import org.apache.pinot.common.datatable.DataTable;
 import org.apache.pinot.common.utils.HashUtil;
+import org.apache.pinot.core.common.datatable.DataTableBuilderFactory;
 import org.apache.pinot.core.transport.server.routing.stats.ServerRoutingStatsManager;
 import org.apache.pinot.spi.exception.QueryErrorCode;
 
@@ -48,9 +50,6 @@ public class AsyncQueryResponse implements QueryResponse {
   private final long _timeoutMs;
   private final ServerRoutingStatsManager _serverRoutingStatsManager;
   private final boolean _skipUnavailableServers;
-  // Servers whose latch slot has already been released via a down-path (skipServerResponse or markServerUnavailable).
-  // A server can be reported down more than once for the same query
-  private final Set<ServerRoutingInstance> _countedDownServers = ConcurrentHashMap.newKeySet();
 
   private volatile ServerRoutingInstance _failedServer;
   private volatile Exception _exception;
@@ -214,9 +213,31 @@ void markRequestSent(ServerRoutingInstance serverRoutingInstance, int requestSen
     _responseMap.get(serverRoutingInstance).markRequestSent(requestSentLatencyMs);
   }
 
+  void receiveDeserializationError(ServerRoutingInstance serverRoutingInstance, Channel channel, Exception exception) {
+    Preconditions.checkNotNull(channel, "Channel must not be null");
+    if (!shouldActOnServerDown(serverRoutingInstance, channel)) {
+      return;
+    }
+    ServerResponse response = _responseMap.get(serverRoutingInstance);
+    if (response == null || !response.tryClaimCompletion()) {
+      return;
+    }
+    _failedServer = serverRoutingInstance;
+    DataTable dataTable = DataTableBuilderFactory.getEmptyDataTable();
+    dataTable.getMetadata().put(DataTable.MetadataKey.REQUEST_ID.getName(), Long.toString(_requestId));
+    dataTable.addException(QueryErrorCode.DATA_TABLE_DESERIALIZATION.getId(),
+        exception.getMessage() != null ? exception.getMessage() : exception.toString());
+    response.receiveDeserializationError(dataTable);
+    _numServersResponded.getAndIncrement();
+    _countDownLatch.countDown();
+  }
+
   void receiveDataTable(ServerRoutingInstance serverRoutingInstance, DataTable dataTable, int responseSize,
       int deserializationTimeMs) {
     ServerResponse response = _responseMap.get(serverRoutingInstance);
+    if (response == null || !response.tryClaimCompletion()) {
+      return;
+    }
     response.receiveDataTable(dataTable, responseSize, deserializationTimeMs);
 
     _numServersResponded.getAndIncrement();
@@ -238,8 +259,11 @@ private void failQuery(ServerRoutingInstance serverRoutingInstance, Exception ex
     if (reportServer) {
       _failedServer = serverRoutingInstance;
     }
-    _countedDownServers.add(serverRoutingInstance);
     _exception = exception;
+    ServerResponse response = _responseMap.get(serverRoutingInstance);
+    if (response != null) {
+      response.tryClaimCompletion();
+    }
     int count = (int) _countDownLatch.getCount();
     for (int i = 0; i < count; i++) {
       _countDownLatch.countDown();
@@ -268,7 +292,8 @@ boolean markServerUnavailable(ServerRoutingInstance serverRoutingInstance, @Null
       // Best-effort: degrade to partial results. Record the down server so the failure detector can quarantine it from
       // routing, but do NOT set the query-global exception/status (no BROKER_REQUEST_SEND error, query stays
       // COMPLETED)
-      if (_countedDownServers.add(serverRoutingInstance)) {
+      ServerResponse response = _responseMap.get(serverRoutingInstance);
+      if (response != null && response.tryClaimCompletion()) {
         if (reportServer) {
           _failedServer = serverRoutingInstance;
         }
@@ -281,37 +306,35 @@ boolean markServerUnavailable(ServerRoutingInstance serverRoutingInstance, @Null
     return false;
   }
 
-  /// Cancels the query because the broker is shedding it (eg. direct-memory OOM), not because a server is unavailable
+  /// Cancels the query because the broker is shedding it (eg. direct-memory OOM), not because a server is unavailable.
+  /// Independent of [ServerResponse#isCompleted()] so a query that already skipped `serverRoutingInstance` (e.g. under
+  /// `skipUnavailableServers`) still fails immediately instead of waiting until timeout for other servers whose
+  /// channels were closed.
   void cancelQuery(ServerRoutingInstance serverRoutingInstance, Exception exception) {
-    if (!shouldActOnServerDown(serverRoutingInstance)) {
+    ServerResponse serverResponse = _responseMap.get(serverRoutingInstance);
+    if (serverResponse == null || serverResponse.getDataTable() != null) {
       return;
     }
     markQueryFailed(serverRoutingInstance, exception);
   }
 
   /// Returns `tr
```

**File**: `pinot-core/src/main/java/org/apache/pinot/core/transport/DataTableHandler.java` (modified, +32/-21)
```diff
@@ -89,33 +89,44 @@ protected void channelRead0(ChannelHandlerContext ctx, ByteBuf msg) {
     _queryRouter.recordResponse(_serverRoutingInstance);
     int responseSize = msg.readableBytes();
     _brokerMetrics.addMeteredGlobalValue(BrokerMeter.NETTY_CONNECTION_BYTES_RECEIVED, responseSize);
+    long deserializationStartTimeMs = System.currentTimeMillis();
+    ThreadResourceSnapshot resourceSnapshot = new ThreadResourceSnapshot();
+    DataTable dataTable;
     try {
-      long deserializationStartTimeMs = System.currentTimeMillis();
-      ThreadResourceSnapshot resourceSnapshot = new ThreadResourceSnapshot();
-      DataTable dataTable = DataTableFactory.getDataTable(msg.nioBuffer());
-      _queryRouter.receiveDataTable(_serverRoutingInstance, dataTable, responseSize,
-          (int) (System.currentTimeMillis() - deserializationStartTimeMs));
-      long cpuTimeNs = resourceSnapshot.getCpuTimeNs();
-      long allocatedBytes = resourceSnapshot.getAllocatedBytes();
-      // QUERY scope - keyed by query id
-      Map<String, String> metadata = dataTable.getMetadata();
-      String queryId = metadata.get(DataTable.MetadataKey.QUERY_ID.getName());
-      // NOTE: Fallback to REQUEST_ID for backwards compatibility. When query id is explicitly provided, and is
-      //       different from request id, this resource usage won't be tracked.
-      if (queryId == null) {
-        queryId = metadata.get(DataTable.MetadataKey.REQUEST_ID.getName());
-      }
-      _threadAccountant.updateUntrackedResourceUsage(queryId, cpuTimeNs, allocatedBytes, TrackingScope.QUERY);
-      // WORKLOAD scope - keyed by workload name
-      // Use default workload name if not present
-      String workloadName = metadata.getOrDefault(DataTable.MetadataKey.WORKLOAD_NAME.getName(),
-          CommonConstants.Accounting.DEFAULT_WORKLOAD_NAME);
-      _threadAccountant.updateUntrackedResourceUsage(workloadName, cpuTimeNs, allocatedBytes, TrackingScope.WORKLOAD);
+      dataTable = DataTableFactory.getDataTable(msg.nioBuffer());
     } catch (Exception e) {
       LOGGER.error("Caught exception while deserializing data table of size: {} from server: {}", responseSize,
           _serverRoutingInstance, e);
       _brokerMetrics.addMeteredGlobalValue(BrokerMeter.DATA_TABLE_DESERIALIZATION_EXCEPTIONS, 1);
+      // Closing the channel is used as a conservative recovery policy (note that LengthFieldBasedFrameDecoder
+      // has already isolated this frame before DataTable parsing, a deserialization exception does not itself establish
+      // broken TCP framing, and the completion guard handles late responses for requests already completed).
+      try {
+        _queryRouter.markServerDeserializationError(_serverRoutingInstance, ctx.channel(), e);
+      } finally {
+        ctx.close();
+      }
+      return;
+    }
+
+    _queryRouter.receiveDataTable(_serverRoutingInstance, dataTable, responseSize,
+        (int) (System.currentTimeMillis() - deserializationStartTimeMs));
+    long cpuTimeNs = resourceSnapshot.getCpuTimeNs();
+    long allocatedBytes = resourceSnapshot.getAllocatedBytes();
+    // QUERY scope - keyed by query id
+    Map<String, String> metadata = dataTable.getMetadata();
+    String queryId = metadata.get(DataTable.MetadataKey.QUERY_ID.getName());
+    // NOTE: Fallback to REQUEST_ID for backwards compatibility. When query id is explicitly provided, and is
+    //       different from request id, this resource usage won't be tracked.
+    if (queryId == null) {
+      queryId = metadata.get(DataTable.MetadataKey.REQUEST_ID.getName());
     }
+    _threadAccountant.updateUntrackedResourceUsage(queryId, cpuTimeNs, allocatedBytes, TrackingScope.QUERY);
+    // WORKLOAD scope - keyed by workload name
+    // Use default workload name if not present
+    String workloadName = metadata.getOrDefault(DataTable.MetadataKey.WORKLOAD_NAME.getName(),
+        CommonConstants.Accounting.DEFAULT_WORKLOAD_NAME);
+    _threadAccountant.updateUntrackedResourceUsage(workloadName, cpuTimeNs, allocatedBytes, TrackingScope.WORKLOAD);
   }
 
   @Override
```

**File**: `pinot-core/src/main/java/org/apache/pinot/core/transport/QueryRouter.java` (modified, +14/-1)
```diff
@@ -19,6 +19,7 @@
 package org.apache.pinot.core.transport;
 
 import com.google.common.annotations.VisibleForTesting;
+import com.google.common.base.Preconditions;
 import io.netty.channel.Channel;
 import java.util.ArrayList;
 import java.util.List;
@@ -47,6 +48,7 @@
 import org.apache.pinot.spi.accounting.ThreadAccountant;
 import org.apache.pinot.spi.config.table.TableType;
 import org.apache.pinot.spi.env.PinotConfiguration;
+import org.apache.pinot.spi.exception.QueryErrorCode;
 import org.apache.pinot.spi.utils.CommonConstants.Broker;
 import org.apache.pinot.spi.utils.builder.TableNameBuilder;
 import org.apache.pinot.sql.parsers.CalciteSqlCompiler;
@@ -280,7 +282,10 @@ public boolean ping(ServerInstance serverInstance, long timeoutMs) {
         }
       }
       for (SentPing sentPing : sentPings) {
-        if (sentPing.response().getFinalResponses().values().iterator().next().getDataTable() == null) {
+        DataTable dataTable = sentPing.response().getFinalResponses().values().iterator().next().getDataTable();
+        // A decoded error (such as a legacy server's table-missing reply) proves liveness; a synthetic error does not.
+        if (dataTable == null
+            || dataTable.getExceptions().containsKey(QueryErrorCode.DATA_TABLE_DESERIALIZATION.getId())) {
           answered = false;
           sentPing.channel().close();
         }
@@ -465,6 +470,14 @@ void receiveDataTable(ServerRoutingInstance serverRoutingInstance, DataTable dat
     }
   }
 
+  void markServerDeserializationError(ServerRoutingInstance serverRoutingInstance, Channel channel,
+      Exception exception) {
+    Preconditions.checkNotNull(channel, "Channel must not be null");
+    for (AsyncQueryResponse asyncQueryResponse : _asyncQueryResponseMap.values()) {
+      asyncQueryResponse.receiveDeserializationError(serverRoutingInstance, channel, exception);
+    }
+  }
+
   /// Marks a server as unavailable for every in-flight query. Called when a server's channel goes inactive
   /// ([DataTableHandler]) or a request write to it fails ([ServerChannels]). Queries submitted with
   /// `skipUnavailableServers=true` degrade to partial results for this genuine unavailability; others are failed.
```

**File**: `pinot-core/src/main/java/org/apache/pinot/core/transport/ServerResponse.java` (modified, +15/-0)
```diff
@@ -19,6 +19,7 @@
 package org.apache.pinot.core.transport;
 
 import io.netty.channel.Channel;
+import java.util.concurrent.atomic.AtomicBoolean;
 import javax.annotation.Nullable;
 import javax.annotation.concurrent.ThreadSafe;
 import org.apache.pinot.common.datatable.DataTable;
@@ -28,6 +29,7 @@
 @ThreadSafe
 public class ServerResponse {
   private final long _startTimeMs;
+  private final AtomicBoolean _completed = new AtomicBoolean(false);
   private volatile long _submitRequestTimeMs;
   // The channel the request was written to, so that a channel going down only affects the queries written to it
   private volatile Channel _channel;
@@ -105,10 +107,23 @@ void markRequestSent(int requestSentLatencyMs) {
     _requestSentLatencyMs = requestSentLatencyMs;
   }
 
+  boolean tryClaimCompletion() {
+    return _completed.compareAndSet(false, true);
+  }
+
+  boolean isCompleted() {
+    return _completed.get();
+  }
+
   void receiveDataTable(DataTable dataTable, int responseSize, int deserializationTimeMs) {
     _receiveDataTableTimeMs = System.currentTimeMillis();
     _dataTable = dataTable;
     _responseSize = responseSize;
     _deserializationTimeMs = deserializationTimeMs;
   }
+
+  // Record synthetic error DataTable without setting receive timestamp so responseDelayMs remains -1
+  void receiveDeserializationError(DataTable dataTable) {
+    _dataTable = dataTable;
+  }
 }
```

**File**: `pinot-core/src/test/java/org/apache/pinot/core/transport/AsyncQueryResponseTest.java` (modified, +148/-0)
```diff
@@ -26,6 +26,7 @@
 import org.apache.pinot.core.transport.server.routing.stats.ServerRoutingStatsManager;
 import org.apache.pinot.spi.config.table.TableType;
 import org.apache.pinot.spi.exception.QueryCancelledException;
+import org.apache.pinot.spi.exception.QueryErrorCode;
 import org.testng.annotations.Test;
 
 import static org.mockito.ArgumentMatchers.any;
@@ -38,6 +39,7 @@
 import static org.testng.Assert.assertFalse;
 import static org.testng.Assert.assertNotNull;
 import static org.testng.Assert.assertNull;
+import static org.testng.Assert.assertSame;
 import static org.testng.Assert.assertTrue;
 
 
@@ -81,6 +83,28 @@ public void testMarkServerCancelledAlwaysFailsEvenWithSkip() {
     assertEquals(response.getFailedServer(), SERVER_1);
   }
 
+  @Test(timeOut = 5_000L)
+  public void testCancelQueryAfterSkipServerResponseImmediatelyFails()
+      throws Exception {
+    AsyncQueryResponse response = newResponse(Set.of(SERVER_1, SERVER_2), 10_000L, true);
+
+    response.skipServerResponse(SERVER_1);
+    assertEquals(response.getStatus(), QueryResponse.Status.IN_PROGRESS);
+
+    QueryCancelledException cancellationException =
+        new QueryCancelledException("Query cancelled as broker is out of direct memory");
+    response.cancelQuery(SERVER_1, cancellationException);
+
+    assertEquals(response.getStatus(), QueryResponse.Status.FAILED);
+    assertSame(response.getException(), cancellationException);
+    assertEquals(response.getFailedServer(), SERVER_1);
+    // Must return immediately without waiting for the 10s timeout on SERVER_2.
+    Map<ServerRoutingInstance, ServerResponse> responses = response.getFinalResponses();
+    assertEquals(responses.size(), 2);
+    assertEquals(response.getStatus(), QueryResponse.Status.FAILED);
+    assertSame(response.getException(), cancellationException);
+  }
+
   @Test
   public void testMarkServerUnavailableWithoutFlagFails() {
     // Genuine unavailability but the flag is off: the whole query must still fail.
@@ -128,6 +152,7 @@ public void testSkipServerResponseThenUnavailableIsIdempotent()
     // The send-time skip also records the server for quarantine.
     assertEquals(response.getFailedServer(), SERVER_1);
   }
+
   /// A channel going down only affects the query written to it. A request whose channel is not known yet has not been
   /// written, so no channel going down concerns it: its own write or connect settles it.
   @Test
@@ -261,4 +286,127 @@ public void testAnsweredQueryRecordsNoTimeout()
     verify(queryRouter, never()).recordServerTimeout(eq(SERVER_1), anyLong(), any());
     assertNull(response.getFailedServer());
   }
+
+  @Test
+  public void testReceiveDeserializationErrorSetsFailedServerAndDataTable() {
+    Channel channel = mock(Channel.class);
+    AsyncQueryResponse response = newResponse(Set.of(SERVER_1, SERVER_2), 10_000L, true);
+    response.markRequestChannel(SERVER_1, channel);
+
+    response.receiveDeserializationError(SERVER_1, channel, new RuntimeException("bad bytes"));
+
+    // The query is not failed globally
+    assertNull(response.getException());
+    assertEquals(response.getStatus(), QueryResponse.Status.IN_PROGRESS);
+    // The failed server is recorded for the failure detector
+    assertEquals(response.getFailedServer(), SERVER_1);
+
+    // The ServerResponse contains a synthetic DataTable with DATA_TABLE_DESERIALIZATION
+    ServerResponse serverResponse = response.getCurrentResponses().get(SERVER_1);
+    assertNotNull(serverResponse);
+    assertNotNull(serverResponse.getDataTable());
+    assertTrue(serverResponse.getDataTable().getExceptions()
+        .containsKey(QueryErrorCode.DATA_TABLE_DESERIALIZATION.getId()));
+    assertEquals(serverResponse.getResponseSize(), 0);
+    assertEquals(serverResponse.getDeserializationTimeMs(), 0);
+    assertEquals(serverResponse.getResponseDelayMs(), -1);
+  }
+
+  @Test
+  public void testSkipServerResponseThenDeserializationErrorIsIdempotent()
+      throws Exception {
+    Channel channel = mock(Channel.class);
+    AsyncQueryResponse response = newResponse(Set.of(SERVER_1, SERVER_2), 0L, true);
+    response.markRequestChannel(SERVER_1, channel);
+
+    response.skipServerResponse(SERVER_1);
+    // The later deserialization error for the same server must be a no-op for the latch.
+    response.receiveDeserializationError(SERVER_1, channel, new RuntimeException("bad bytes"));
+
+    // Only SERVER_1's single slot was released; SERVER_2 never responds, so the query must TIME OUT, not COMPLETE.
+    Map<ServerRoutingInstance, ServerResponse> responses = response.getFinalResponses();
+    assertEquals(responses.size(), 2);
+    assertEquals(response.getStatus(), QueryResponse.Status.TIMED_OUT);
+    assertNull(response.getException());
+    assertEquals(response.getFailedServer(), SERVER_1);
+  }
+
+  @Test
+  public void testReceiveDeserializationErrorThenServerUnavailableIsIdempotent()
+      throws Exception {
+    Channel channel = mock(Chann
```

**File**: `pinot-core/src/test/java/org/apache/pinot/core/transport/QueryRoutingTest.java` (modified, +217/-8)
```diff
@@ -24,6 +24,7 @@
 import io.netty.buffer.ByteBuf;
 import io.netty.buffer.Unpooled;
 import io.netty.channel.Channel;
+import io.netty.channel.ChannelFuture;
 import io.netty.channel.ChannelHandler;
 import io.netty.channel.ChannelHandlerContext;
 import io.netty.channel.ChannelInboundHandlerAdapter;
@@ -46,6 +47,7 @@
 import java.util.HashMap;
 import java.util.List;
 import java.util.Map;
+import java.util.Set;
 import java.util.concurrent.ConcurrentHashMap;
 import java.util.concurrent.CopyOnWriteArrayList;
 import java.util.concurrent.CountDownLatch;
@@ -101,6 +103,7 @@
 public class QueryRoutingTest {
   private static final BrokerRequest BROKER_REQUEST =
       CalciteSqlCompiler.compileToBrokerRequest("SELECT * FROM testTable");
+  private static final long PING_PRIMING_REQUEST_ID = 123L;
 
   private QueryRouter _queryRouter;
   private ServerRoutingStatsManager _serverRoutingStatsManager;
@@ -342,18 +345,17 @@ public void testInvalidResponse()
     assertEquals(response.size(), 1);
     assertTrue(response.containsKey(_offlineServerRoutingInstance));
     ServerResponse serverResponse = response.get(_offlineServerRoutingInstance);
-    assertNull(serverResponse.getDataTable());
+    assertNotNull(serverResponse.getDataTable());
+    assertTrue(serverResponse.getDataTable().getExceptions()
+        .containsKey(QueryErrorCode.DATA_TABLE_DESERIALIZATION.getId()));
     assertEquals(serverResponse.getResponseDelayMs(), -1);
     assertEquals(serverResponse.getResponseSize(), 0);
     assertEquals(serverResponse.getDeserializationTimeMs(), 0);
-    // Query should time out
-    assertTrue(System.currentTimeMillis() - startTimeMs >= 1000);
-    // A request left unanswered until the deadline produces a timeout and nothing else: the send succeeded and the
-    // channel was never torn down, so no failed server is reported. This is why the broker's failure detector cannot
-    // rely on getFailedServer() alone -- see FailureDetector#notifyServerNotResponded.
-    assertEquals(asyncQueryResponse.getStatus(), QueryResponse.Status.TIMED_OUT);
+    assertEquals(asyncQueryResponse.getStatus(), QueryResponse.Status.COMPLETED);
     assertNull(asyncQueryResponse.getException());
-    assertNull(asyncQueryResponse.getFailedServer());
+    assertEquals(asyncQueryResponse.getFailedServer(), _offlineServerRoutingInstance);
+    // Query should return immediately without waiting for timeout
+    assertTrue(System.currentTimeMillis() - startTimeMs < 1000);
     _requestCount += 2;
     waitForStatsUpdate(_requestCount);
     assertEquals(_serverRoutingStatsManager.fetchNumInFlightRequestsForServer(serverId).intValue(), 0);
@@ -1258,6 +1260,121 @@ public void testUndecodableResponseStillCountsAsAnswer() {
     }
   }
 
+  @Test
+  public void testMultiServerPartialResultsOnDeserializationError()
+      throws Exception {
+    long requestId = 123;
+    DataSchema dataSchema =
+        new DataSchema(new String[]{"column1"}, new DataSchema.ColumnDataType[]{DataSchema.ColumnDataType.STRING});
+    DataTableBuilder builder = DataTableBuilderFactory.getDataTableBuilder(dataSchema);
+    builder.startRow();
+    builder.setColumn(0, "value1");
+    builder.finishRow();
+    DataTable dataTableSuccess = builder.build();
+    dataTableSuccess.getMetadata().put(MetadataKey.REQUEST_ID.getName(), Long.toString(requestId));
+    byte[] successResponseBytes = dataTableSuccess.toBytes();
+
+    long timeoutMs = 10_000L;
+    QueryServer healthyServer = getQueryServer(0, successResponseBytes, 0);
+    int healthyPort = startAndGetPort(healthyServer);
+    QueryServer invalidServer = getQueryServer(0, new byte[0], 0);
+    int invalidPort = startAndGetPort(invalidServer);
+
+    QueryRouter queryRouter = newQueryRouterWithoutStats();
+    try {
+      ServerInstance healthyInstance = new ServerInstance("localhost", healthyPort);
+      ServerInstance invalidInstance = new ServerInstance("localhost", invalidPort);
+      ServerRoutingInstance healthyRoutingInstance =
+          healthyInstance.toServerRoutingInstance(TableType.OFFLINE, ServerInstance.RoutingType.NETTY);
+      ServerRoutingInstance invalidRoutingInstance =
+          invalidInstance.toServerRoutingInstance(TableType.OFFLINE, ServerInstance.RoutingType.NETTY);
+      Map<ServerInstance, SegmentsToQuery> routingTable =
+          Map.of(healthyInstance, new SegmentsToQuery(List.of(), List.of()),
+              invalidInstance, new SegmentsToQuery(List.of(), List.of()));
+
+      BrokerRequest brokerRequest =
+          CalciteSqlCompiler.compileToBrokerRequest("SET skipUnavailableServers=true; SELECT * FROM testTable");
+      long startTime = System.currentTimeMillis();
+      AsyncQueryResponse asyncQueryResponse =
+          queryRouter.submitQuery(requestId, "testTable", brokerRequest, routingTable, null, null, timeoutMs);
+      Map<ServerRoutingInstance, ServerResponse> response = asyncQueryResponse.getFinalResponses();
+      long elapsed = System.currentTimeM
```

**File**: `pinot-spi/src/main/java/org/apache/pinot/spi/exception/QueryErrorCode.java` (modified, +2/-0)
```diff
@@ -55,6 +55,7 @@ public enum QueryErrorCode {
   BROKER_INSTANCE_MISSING(420, "BrokerInstanceMissingError", Response.Status.SERVICE_UNAVAILABLE),
   BROKER_REQUEST_SEND(425, "BrokerRequestSend", Response.Status.SERVICE_UNAVAILABLE),
   SERVER_NOT_RESPONDING(427, "ServerNotResponding", Response.Status.SERVICE_UNAVAILABLE),
+  DATA_TABLE_DESERIALIZATION(428, "DataTableDeserializationError", Response.Status.INTERNAL_SERVER_ERROR),
   TOO_MANY_REQUESTS(429, "TooManyRequests", Response.Status.TOO_MANY_REQUESTS),
   WORKLOAD_BUDGET_EXCEEDED(430, "WorkloadBudgetExceededError", Response.Status.TOO_MANY_REQUESTS),
   INTERNAL(450, "InternalError", Response.Status.INTERNAL_SERVER_ERROR),
@@ -78,6 +79,7 @@ public enum QueryErrorCode {
       QUERY_SCHEDULING_TIMEOUT,
       EXECUTION_TIMEOUT,
       BROKER_TIMEOUT,
+      DATA_TABLE_DESERIALIZATION,
       SERVER_SEGMENT_MISSING,
       BROKER_SEGMENT_UNAVAILABLE,
       SERVER_NOT_RESPONDING,
```

---

### Incident Patch 3: `92ba9917` (2026-12-19)
**Commit Message**: [controller] Require an explicit grant for raw ZooKeeper reads (#20487)

* Require an explicit grant for raw ZooKeeper reads

* Validate fine-grained permissions for ZooKeeper users

**File**: `pinot-broker/src/main/java/org/apache/pinot/broker/broker/ZkBasicAuthAccessControlFactory.java` (modified, +4/-3)
```diff
@@ -164,10 +164,11 @@ private Optional<ZkBasicAuthPrincipal> getPrincipalAuth(RequesterIdentity reques
           continue;
         }
 
-        ZkBasicAuthPrincipal principal = BasicAuthPrincipalUtils.extractBasicAuthPrincipal(userConfig);
+        Optional<ZkBasicAuthPrincipal> principal = BasicAuthPrincipalUtils.tryExtractBasicAuthPrincipal(userConfig);
         // A user config can change while credentials are being verified.
-        if (passwordMatches(principal, password) && _userCache.getBrokerUserConfigForUsername(username) == userConfig) {
-          return Optional.of(principal);
+        if (principal.isPresent() && passwordMatches(principal.get(), password)
+            && _userCache.getBrokerUserConfigForUsername(username) == userConfig) {
+          return principal;
         }
       }
       return Optional.empty();
```

**File**: `pinot-common/src/main/java/org/apache/pinot/common/utils/config/AccessControlUserConfigUtils.java` (modified, +16/-1)
```diff
@@ -19,10 +19,13 @@
 package org.apache.pinot.common.utils.config;
 
 import com.fasterxml.jackson.core.JsonProcessingException;
+import com.google.common.base.Preconditions;
 import java.util.HashMap;
 import java.util.List;
 import java.util.Map;
 import java.util.stream.Collectors;
+import javax.annotation.Nullable;
+import org.apache.commons.lang3.StringUtils;
 import org.apache.helix.zookeeper.datamodel.ZNRecord;
 import org.apache.pinot.spi.config.user.AccessType;
 import org.apache.pinot.spi.config.user.UserConfig;
@@ -46,13 +49,15 @@ public static UserConfig fromZNRecord(ZNRecord znRecord) {
 
     List<String> tableList = znRecord.getListField(UserConfig.TABLES_KEY);
     List<String> excludeTableList = znRecord.getListField(UserConfig.EXCLUDE_TABLES_KEY);
+    List<String> fineGrainedPermissionList = znRecord.getListField(UserConfig.FINE_GRAINED_PERMISSIONS_KEY);
 
     List<String> permissionListFromZNRecord = znRecord.getListField(UserConfig.PERMISSIONS_KEY);
     List<AccessType> permissionList = null;
     if (permissionListFromZNRecord != null) {
       permissionList = permissionListFromZNRecord.stream().map(x -> AccessType.valueOf(x)).collect(Collectors.toList());
     }
-    return new UserConfig(username, password, component, role, tableList, excludeTableList, permissionList);
+    return new UserConfig(username, password, component, role, tableList, excludeTableList, permissionList,
+        fineGrainedPermissionList);
   }
 
   public static ZNRecord toZNRecord(UserConfig userConfig)
@@ -82,10 +87,20 @@ public static ZNRecord toZNRecord(UserConfig userConfig)
       listFields.put(UserConfig.PERMISSIONS_KEY,
           userConfig.getPermissions().stream().map(e -> e.toString()).collect(Collectors.toList()));
     }
+    List<String> fineGrainedPermissionList = userConfig.getFineGrainedPermissions();
+    validateFineGrainedPermissions(fineGrainedPermissionList);
+    if (fineGrainedPermissionList != null) {
+      listFields.put(UserConfig.FINE_GRAINED_PERMISSIONS_KEY, fineGrainedPermissionList);
+    }
 
     ZNRecord znRecord = new ZNRecord(userConfig.getUserName());
     znRecord.setSimpleFields(simpleFields);
     znRecord.setListFields(listFields);
     return znRecord;
   }
+
+  public static void validateFineGrainedPermissions(@Nullable List<String> permissions) {
+    Preconditions.checkArgument(permissions == null || permissions.stream().allMatch(StringUtils::isNotBlank),
+        "Fine-grained permissions must contain only non-blank action names");
+  }
 }
```

**File**: `pinot-common/src/test/java/org/apache/pinot/common/utils/config/AccessControlUserConfigUtilsTest.java` (added, +57/-0)
```diff
@@ -0,0 +1,57 @@
+/**
+ * Licensed to the Apache Software Foundation (ASF) under one
+ * or more contributor license agreements.  See the NOTICE file
+ * distributed with this work for additional information
+ * regarding copyright ownership.  The ASF licenses this file
+ * to you under the Apache License, Version 2.0 (the
+ * "License"); you may not use this file except in compliance
+ * with the License.  You may obtain a copy of the License at
+ *
+ *   http://www.apache.org/licenses/LICENSE-2.0
+ *
+ * Unless required by applicable law or agreed to in writing,
+ * software distributed under the License is distributed on an
+ * "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
+ * KIND, either express or implied.  See the License for the
+ * specific language governing permissions and limitations
+ * under the License.
+ */
+package org.apache.pinot.common.utils.config;
+
+import java.util.Arrays;
+import java.util.List;
+import org.apache.helix.zookeeper.datamodel.ZNRecord;
+import org.apache.pinot.spi.config.user.AccessType;
+import org.apache.pinot.spi.config.user.UserConfig;
+import org.testng.annotations.Test;
+
+import static org.testng.Assert.assertEquals;
+import static org.testng.Assert.expectThrows;
+
+
+public class AccessControlUserConfigUtilsTest {
+
+  @Test
+  public void testFineGrainedPermissionsRoundTripInSeparateListField()
+      throws Exception {
+    UserConfig userConfig = new UserConfig("testUser", "testPassword", "CONTROLLER", "ADMIN",
+        List.of("table1"), List.of("excludedTable"), List.of(AccessType.READ), List.of("GetZnode"));
+
+    ZNRecord znRecord = AccessControlUserConfigUtils.toZNRecord(userConfig);
+    assertEquals(znRecord.getListField(UserConfig.PERMISSIONS_KEY), List.of("READ"));
+    assertEquals(znRecord.getListField(UserConfig.FINE_GRAINED_PERMISSIONS_KEY), List.of("GetZnode"));
+
+    UserConfig deserialized = AccessControlUserConfigUtils.fromZNRecord(znRecord);
+    assertEquals(deserialized.getPermissions(), List.of(AccessType.READ));
+    assertEquals(deserialized.getFineGrainedPermissions(), List.of("GetZnode"));
+  }
+
+  @Test
+  public void testRejectsInvalidFineGrainedPermissionsBeforeSerialization() {
+    for (List<String> permissions : List.of(Arrays.asList("GetZnode", null), List.of(" "))) {
+      UserConfig userConfig = new UserConfig("testUser", "testPassword", "CONTROLLER", "ADMIN",
+          List.of(), List.of(), List.of(), permissions);
+      expectThrows(IllegalArgumentException.class, () -> AccessControlUserConfigUtils.toZNRecord(userConfig));
+    }
+  }
+}
```

**File**: `pinot-controller/src/main/java/org/apache/pinot/controller/api/access/AccessControl.java` (modified, +4/-2)
```diff
@@ -75,9 +75,11 @@ default boolean canWriteMaterializedView(HttpHeaders httpHeaders, String tableNa
     return false;
   }
 
-  /// Determine whether authentication is required for annotated (controller) endpoints only
+  /// Determines whether the controller filter protects only endpoints annotated with [Authenticate].
   ///
-  /// @return `true` if annotated methods are protected only, `false` otherwise
+  /// When the filter runs, it also checks [org.apache.pinot.core.auth.Authorize] actions where present.
+  ///
+  /// @return `true` to protect only endpoints annotated with [Authenticate], `false` otherwise
   default boolean protectAnnotatedOnly() {
     return true;
   }
```

**File**: `pinot-controller/src/main/java/org/apache/pinot/controller/api/access/BaseBasicAuthAccessControl.java` (modified, +3/-0)
```diff
@@ -123,6 +123,9 @@ private void warnOnceAboutTableScope(P principal, String endpointUrl) {
   @Override
   public final boolean hasAccess(HttpHeaders httpHeaders, TargetType targetType, String targetId, String action) {
     Optional<P> principal = getPrincipal(httpHeaders);
+    if (Actions.Cluster.GET_ZNODE.equals(action)) {
+      return principal.filter(p -> p.hasExplicitActionPermission(Actions.Cluster.GET_ZNODE)).isPresent();
+    }
     if (targetType == TargetType.CLUSTER && (Actions.Cluster.CREATE_USER.equals(action)
         || Actions.Cluster.UPDATE_USER.equals(action) || Actions.Cluster.DELETE_USER.equals(action))) {
       return principal.filter(BaseBasicAuthAccessControl::canManageUsers).isPresent();
```

**File**: `pinot-controller/src/main/java/org/apache/pinot/controller/api/access/BasicAuthAccessControlFactory.java` (modified, +6/-0)
```diff
@@ -48,6 +48,12 @@
 /// as a service identity — realtime segment completion, minion task callbacks — must therefore be left unrestricted.
 /// Set `controller.admin.access.control.materializedViewWriterPrincipals` to the comma-separated names of
 /// authenticated principals trusted to publish managed materialized views.
+///
+/// When upgrading, instance and cluster UI views that read ZooKeeper require an unrestricted principal with an
+/// explicit `GetZnode` grant. For a read-only operator, set
+/// `controller.admin.access.control.principals.<name>.permissions=read,GetZnode`. A nonempty list also replaces the
+/// default CRUD wildcard: include each other operation the principal still needs. Grant raw reads only to operators
+/// trusted with unredacted cluster metadata.
 public class BasicAuthAccessControlFactory implements AccessControlFactory {
   private static final String PREFIX = "controller.admin.access.control.principals";
 
```

**File**: `pinot-controller/src/main/java/org/apache/pinot/controller/api/resources/ZookeeperResource.java` (modified, +5/-0)
```diff
@@ -113,6 +113,7 @@ public class ZookeeperResource {
   @GET
   @Path("/zk/get")
   @Authorize(targetType = TargetType.CLUSTER, action = Actions.Cluster.GET_ZNODE)
+  @Authenticate(AccessType.READ)
   @Produces(MediaType.APPLICATION_JSON)
   @ApiOperation(value = "Get content of the znode")
   @ApiResponses(value = {
@@ -342,6 +343,7 @@ public SuccessResponse createNode(
   @GET
   @Path("/zk/ls")
   @Authorize(targetType = TargetType.CLUSTER, action = Actions.Cluster.GET_ZNODE)
+  @Authenticate(AccessType.READ)
   @Produces(MediaType.APPLICATION_JSON)
   @ApiOperation(value = "List the child znodes")
   @ApiResponses(value = {
@@ -365,6 +367,7 @@ public String ls(
   @GET
   @Path("/zk/getChildren")
   @Authorize(targetType = TargetType.CLUSTER, action = Actions.Cluster.GET_ZNODE)
+  @Authenticate(AccessType.READ)
   @Produces(MediaType.APPLICATION_JSON)
   @ApiOperation(value = "Get all child znodes")
   @ApiResponses(value = {
@@ -400,6 +403,7 @@ public String getChildren(
   @GET
   @Path("/zk/lsl")
   @Authorize(targetType = TargetType.CLUSTER, action = Actions.Cluster.GET_ZNODE)
+  @Authenticate(AccessType.READ)
   @Produces(MediaType.APPLICATION_JSON)
   @ApiOperation(value = "List the child znodes along with Stats")
   @ApiResponses(value = {
@@ -424,6 +428,7 @@ public String lsl(
   @GET
   @Path("/zk/stat")
   @Authorize(targetType = TargetType.CLUSTER, action = Actions.Cluster.GET_ZNODE)
+  @Authenticate(AccessType.READ)
   @Produces(MediaType.APPLICATION_JSON)
   @ApiOperation(value = "Get the stat",
       notes = " Use this api to fetch additional details of a znode such as creation time, modified time, numChildren"
```

**File**: `pinot-controller/src/main/resources/app/pages/UserPage.tsx` (modified, +1/-0)
```diff
@@ -89,6 +89,7 @@ const UserPage = () => {
                 usernameWithComponent: item.usernameWithComponent,
                 tables: item.tables ? item.tables: ["ALL"],
                 permissions: item.permissions ? item.permissions : PERMISSIONS,
+                fineGrainedPermissions: item.fineGrainedPermissions,
                 password: item.password
             }
         })
```

#### Recent Merged Pull Requests:
- **PR #20629** (closed): Use UTF-8 for byte reads of OPEN_STRUCT keys planned as strings (@xiangfu0)
- **PR #20628** (2026-12-19): Keep text index doc ids aligned when Lucene rejects a document (@Jackie-Jiang)
- **PR #20627** (2026-12-19): Check canonical UUID primary keys in the source-field data type conversion (@Jackie-Jiang)
- **PR #20626** (2026-12-19): Read source fields that contain the complex-type delimiter or a renamed prefix (@Jackie-Jiang)
- **PR #20624** (2026-12-18): Bump org.codehaus.plexus:plexus-classworlds from 2.12.2 to 2.12.3 (@dependabot[bot])
- **PR #20623** (2026-12-18): Bump com.google.errorprone:error_prone_annotations from 2.53.0 to 2.54.0 (@dependabot[bot])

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

## X. casting an OPEN_STRUCT key for rows without the key

**RULE**:
When implementing operations in `pinot-core/src/main/java/org/apache/pinot/core/common/DataBlockCache.java`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in apache/pinot. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ff9de9ea`: casting an OPEN_STRUCT key for rows without the key. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Java data structures, boundary deserialization, API parsing, or resource lifecycles matching `pinot-core/src/main/java/org/apache/pinot/core/common/DataBlockCache.java`.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Verified production-grade fix pattern:
      try {
        _dataFetcher.fetchIntValues(column, _docIds, _length, intValues);
      } catch (RuntimeException e) {
        unmarkLoaded(FieldSpec.DataType.INT, column);
        throw e;
      }
      try {
        _dataFetcher.fetchLongValues(column, _docIds, _length, longValues);
      } catch (RuntimeException e) {
        unmarkLoaded(FieldSpec.DataType.LONG, column);
        throw e;
      }
      try {
        _dataFetcher.fetchFloatValues(column, _docIds, _length, floatValues);
      } catch (RuntimeException e) {
        unmarkLoaded(FieldSpec.DataType.FLOAT, column);
        throw e;
      }
      try {
        _dataFetcher.fetchDoubleValues(column, _docIds, _length, doubleValues);
      } catch (RuntimeException e) {
        unmarkLoaded(FieldSpec.DataType.DOUBLE, column);
        throw e;
      }
      try {
        _dataFetcher.fetchBigDecimalValues(column, _docIds, _length, bigDecimalValues);
      } catch (RuntimeException e) {
        unmarkLoaded(FieldSpec.DataType.BIG_DECIMAL, column);
        throw e;
      }
      try {
        _dataFetcher.fetchStringValues(column, _docIds, _length, stringValues);
      } catch (RuntimeException e) {
        unmarkLoaded(
```

**NEGATIVE CONSTRAINT**:
```java
// Induced defect failure mode:
      _dataFetcher.fetchIntValues(column, _docIds, _length, intValues);
      _dataFetcher.fetchLongValues(column, _docIds, _length, longValues);
      _dataFetcher.fetchFloatValues(column, _docIds, _length, floatValues);
      _dataFetcher.fetchDoubleValues(column, _docIds, _length, doubleValues);
      _dataFetcher.fetchBigDecimalValues(column, _docIds, _length, bigDecimalValues);
      _dataFetcher.fetchStringValues(column, _docIds, _length, stringValues);
      _dataFetcher.fetchBytesValues(column, _docIds, _length, bytesValues);
      _dataFetcher.fetchIntValues(column, _docIds, _length, intValues);
      _dataFetcher.fetchLongValues(column, _docIds, _length, longValues);
      _dataFetcher.fetchFloatValues(col
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ff9de9ea` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
