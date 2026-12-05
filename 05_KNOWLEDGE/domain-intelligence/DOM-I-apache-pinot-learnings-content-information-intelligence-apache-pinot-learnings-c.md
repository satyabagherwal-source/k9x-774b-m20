# Domain I — Content & Information Intelligence: Content & Information Intelligence: apache-pinot-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "apache-pinot-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T23:07:50.490Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-apache-pinot-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache-pinot-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T23:07:50.490Z`  
> **Learning ID**: `LEARN-EVO-apache-pinot-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), G (Architecture Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), E (Creative Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from apache-pinot-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/apache-pinot-learnings.md`  
> **Source**: github ([https://github.com/apache/pinot](https://github.com/apache/pinot))  
> **Source Version**: `94cd9fbb`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-05T23:07:43.407Z  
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
> **Harvest Timestamp**: 2026-12-05T23:07:43.401Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `apache/pinot`
- **Description**: Apache Pinot: a real-time analytics database for low-latency SQL and vector search, serving user-facing and agent-facing applications
- **Primary Language / Ecosystem**: Java
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 6180 stars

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
- **Issue #20428** (2026-12-04): **Validate metadata upload staging sources**
  *Symptoms*: Apply the same staging check to single, batch, and reingestion metadata copies. The controller accepts files directly in the destination table's deep-store directory by default.  ### Upgrade  Before upgrading controllers, add each nested or external staging directory to `controller.segment.upload.allowedSources`. For example, `orders=file:///srv/pinot/staging/orders` grants the `orders` table access to that staging tree. A plain directory URI grants that staging tree to all tables. Use the exact stored raw table name, including case. Separate entries with commas and write a comma inside a URI path as `%2C`. Use a directory dedicated to trusted staging data.  ### Verification  Run `PinotSegmentUploadAuthorizationTest` and `SegmentValidationUtilsTest`. The endpoint test checks the HTTP response for an unconfigured staging directory and verifies no segment is registered. Both classes passed locally (24 tests).  This is the shared metadata-copy policy used by #20427. Please merge this PR first. 
  **Post-Mortem & Fix Analysis**:
  > ## [Codecov](https://app.codecov.io/gh/apache/pinot/pull/20428?dropdown=coverage&src=pr&el=h1&utm_medium=referral&utm_source=github&utm_content=comment&utm_campaign=pr+comments&utm_term=apache) Report :x: Patch coverage is `53.00000%` with `47 lines` in your changes missing coverage. Please review. :white_check_mark: Project coverage is 71.26%. Comparing base ([`ae59fc2`](https://app.codecov.io/gh/apache/pinot/commit/ae59fc21f139491bc058fb88333c1153366cfe14?dropdown=coverage&el=desc&utm_medium=referral&utm_source=github&utm_content=comment&utm_campaign=pr+comments&utm_term=apache)) to head ([`720247e`](https://app.codecov.io/gh/apache/pinot/commit/720247e6efcacff1b40201ed82a603dd658d5882?dropdown=coverage&el=desc&utm_medium=referral&utm_source=github&utm_content=comment&utm_campaign=pr+comments&utm_term=apache)). :warning: Report is 24 commits behind head on master.  | [Files with missing lines](https://app.codecov.io/gh/apache/pinot/pull/20428?dropdown=coverage&src=pr&el=tree&utm_medi
  > The metadata copy paths now share one staging rule and setting with the follow-up in #20427. This PR supplies the common implementation and should merge first. Added a real single-metadata endpoint check for a denied staging directory, including the 400 and unchanged segment registration. Both focused classes passed locally (24 tests).

- **Issue #20427** (2026-12-05): **Validate segment upload source URIs**
  *Symptoms*: Validate source locations across segment upload modes using the staging setting introduced in #20428.  ### Upgrade  Before upgrading controllers, configure `controller.segment.upload.allowedSources` on every controller for nested or external staging used by Spark, Hadoop, and standalone push jobs and minion tasks that use METADATA push. This includes the default no-copy mode. Files directly in the destination table's deep-store directory are allowed by default.  Use entries such as `orders=file:///srv/pinot/staging/orders` to scope a staging directory to the exact stored raw table name, including case. Plain directory URIs apply to all tables. Separate entries with commas and encode any comma within a URI path as `%2C`. Use the same HDFS authority in staging entries and upload URIs. A no-copy METADATA upload can reference an explicitly configured HDFS staging prefix when the controller deep store uses another filesystem.  Move HTTP(S) no-copy workflows to approved filesystem staging or URI-mode upload with a configured HTTP(S) prefix and a copy into deep storage. A metadata-only refresh can retain the controller-issued download URL for the same segment.  ### Verification  Run the controller upload authorization and validation tests and the Spark and segment upload integration suites.  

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

### Incident Patch 1: `94cd9fbb` (2026-12-05)
**Commit Message**: Bound archive extraction for controller segment uploads (#20458)

* Bound batch segment metadata archive extraction

* Honor inclusive batch metadata limits

Check the entry count independently from byte accounting and size the batch default for wide tables. TarCompressionUtilsTest exercises a normal metadata archive at and immediately above the byte limit.

* Apply archive limits to controller segment uploads

Use separate metadata and full-segment limits, validate them at startup, and document HTTP 413 across the upload routes.

**File**: `pinot-common/src/main/java/org/apache/pinot/common/utils/TarCompressionUtils.java` (modified, +67/-8)
```diff
@@ -44,6 +44,7 @@
 import org.apache.commons.compress.compressors.CompressorException;
 import org.apache.commons.compress.compressors.CompressorStreamFactory;
 import org.apache.commons.io.IOUtils;
+import org.apache.commons.io.input.BoundedInputStream;
 import org.apache.commons.lang3.StringUtils;
 import org.apache.pinot.common.compression.Lz4CompressorStreamProvider;
 
@@ -199,7 +200,25 @@ public static List<File> untar(File inputFile, File outputDir)
   public static List<File> untar(File inputFile, File outputDir, @Nullable ArchivePathBudget pathBudget)
       throws IOException {
     try (InputStream fileIn = Files.newInputStream(inputFile.toPath())) {
-      return untarWithRateLimiter(fileIn, outputDir, NO_DISK_WRITE_RATE_LIMIT, pathBudget);
+      return untar(fileIn, outputDir, NO_DISK_WRITE_RATE_LIMIT, -1, -1, pathBudget);
+    }
+  }
+
+  /// Extracts a compressed TAR with positive limits on decompressed bytes and file/directory entries.
+  /// The byte limit applies to both the TAR stream and the total size of the extracted files.
+  public static List<File> untarWithLimits(File inputFile, File outputDir, long maxExpandedBytes, int maxEntries)
+      throws IOException {
+    return untarWithLimits(inputFile, outputDir, maxExpandedBytes, maxEntries, null);
+  }
+
+  /// Extracts a compressed TAR with byte and entry limits and an optional shared path budget.
+  public static List<File> untarWithLimits(File inputFile, File outputDir, long maxExpandedBytes, int maxEntries,
+      @Nullable ArchivePathBudget pathBudget)
+      throws IOException {
+    Preconditions.checkArgument(maxExpandedBytes > 0, "Archive byte limit must be positive");
+    Preconditions.checkArgument(maxEntries > 0, "Archive entry limit must be positive");
+    try (InputStream fileIn = Files.newInputStream(inputFile.toPath())) {
+      return untar(fileIn, outputDir, NO_DISK_WRITE_RATE_LIMIT, maxExpandedBytes, maxEntries, pathBudget);
     }
   }
 
@@ -217,24 +236,38 @@ public static List<File> untar(InputStream inputStream, File outputDir)
   /// For security reason, the untarred files must reside in the output directory.
   public static List<File> untarWithRateLimiter(InputStream inputStream, File outputDir, long maxStreamRateInByte)
       throws IOException {
-    return untarWithRateLimiter(inputStream, outputDir, maxStreamRateInByte, null);
+    return untar(inputStream, outputDir, maxStreamRateInByte, -1, -1, null);
   }
 
-  private static List<File> untarWithRateLimiter(InputStream inputStream, File outputDir, long maxStreamRateInByte,
-      @Nullable ArchivePathBudget pathBudget)
+  private static List<File> untar(InputStream inputStream, File outputDir, long maxStreamRateInByte,
+      long maxExpandedBytes, int maxEntries, @Nullable ArchivePathBudget pathBudget)
       throws IOException {
     String outputDirCanonicalPath = outputDir.getCanonicalPath();
     // Prevent partial path traversal
     if (!outputDirCanonicalPath.endsWith(File.separator)) {
       outputDirCanonicalPath += File.separator;
     }
     List<File> untarredFiles = new ArrayList<>();
+    long remainingFileBytes = maxExpandedBytes;
     try (InputStream bufferedIn = new BufferedInputStream(inputStream);
         InputStream compressorIn = COMPRESSOR_STREAM_FACTORY.createCompressorInputStream(bufferedIn);
-        TarArchiveInputStream tarIn = pathBudget == null ? new TarArchiveInputStream(compressorIn)
-            : new PathBudgetTarInputStream(compressorIn, pathBudget)) {
-      ArchiveEntry entry;
+        TarArchiveInputStream tarIn = newTarInputStream(compressorIn, maxExpandedBytes, pathBudget)) {
+      TarArchiveEntry entry;
       while ((entry = tarIn.getNextEntry()) != null) {
+        if (maxEntries > 0 && untarredFiles.size() == maxEntries) {
+          throw new ArchiveExtractionLimitException("Archive exceeds the entry limit");
+        }
+        if (maxExpandedBytes > 0) {
+          // The logical size can exceed the TAR stream size for sparse files.
+          long fileBytes = entry.getRealSize();
+          if (fileBytes < 0) {
+            throw new IOException("Invalid archive entry size");
+          }
+          if (fileBytes > remainingFileBytes) {
+            throw new ArchiveExtractionLimitException("Archive exceeds the expanded byte limit");
+          }
+          remainingFileBytes -= fileBytes;
+        }
         String entryName = entry.getName();
         if (pathBudget != null) {
           pathBudget.charge(entryName);
@@ -287,6 +320,32 @@ private static List<File> untarWithRateLimiter(InputStream inputStream, File out
     return untarredFiles;
   }
 
+  private static TarArchiveInputStream newTarInputStream(InputStream inputStream, long maxExpandedBytes,
+      @Nullable ArchivePathBudget pathBudget)
+      throws IOException {
+    InputStream tarStream = inputStream;
+    if (maxExpandedBytes > 0) {
+      tarStream = BoundedInputStream.builder().setInputStream(inputStream).setMaxCount(maxExpand
```

**File**: `pinot-common/src/test/java/org/apache/pinot/common/utils/TarCompressionUtilsTest.java` (modified, +21/-0)
```diff
@@ -113,6 +113,27 @@ public void testFile(String compressedTarFileExtension)
     assertEquals(FileUtils.readFileToString(untarredFile, StandardCharsets.UTF_8), fileContent);
   }
 
+  @Test
+  public void testExpandedByteLimitIsInclusive()
+      throws IOException, CompressorException {
+    File metadata = new File(DATA_DIR, "metadata.properties");
+    FileUtils.writeStringToFile(metadata, "segment.name=testSegment", StandardCharsets.UTF_8);
+    for (String extension : TarCompressionUtils.COMPRESSOR_NAME_BY_FILE_EXTENSIONS.keySet()) {
+      File archive = new File(TAR_DIR, "metadata" + extension);
+      TarCompressionUtils.createCompressedTarFile(metadata, archive);
+      long expandedBytes;
+      try (InputStream bufferedIn = new BufferedInputStream(Files.newInputStream(archive.toPath()));
+          InputStream in = COMPRESSOR_STREAM_FACTORY.createCompressorInputStream(bufferedIn)) {
+        expandedBytes = in.transferTo(OutputStream.nullOutputStream());
+      }
+
+      assertEquals(TarCompressionUtils.untarWithLimits(archive, UNTAR_DIR, expandedBytes, 1),
+          List.of(new File(UNTAR_DIR, metadata.getName())));
+      expectThrows(TarCompressionUtils.ArchiveExtractionLimitException.class,
+          () -> TarCompressionUtils.untarWithLimits(archive, UNTAR_DIR, expandedBytes - 1, 1));
+    }
+  }
+
   @DataProvider(name = "lz4Implementations")
   public Object[][] lz4Implementations() {
     return new Object[][]{{CompressorStreamFactory.LZ4_FRAMED}, {LZ4_FAST}, {LZ4_HC}};
```

**File**: `pinot-controller/src/main/java/org/apache/pinot/controller/BaseControllerStarter.java` (modified, +1/-1)
```diff
@@ -266,7 +266,7 @@ public void init(PinotConfiguration pinotConfiguration)
         ControllerConf.DEFAULT_DISABLE_GROOVY);
     applyCustomConfigs(_config);
     _config.validateSegmentMetadataEntryLimits();
-    _config.validateSegmentUploadArchivePathLimits();
+    _config.validateSegmentUploadArchiveLimits();
     SegmentUploadSourcePolicy.validateConfiguredSources(_config);
     _config.setClusterIngestionGroovyDisabled(ingestionGroovyDisabled);
 
```

**File**: `pinot-controller/src/main/java/org/apache/pinot/controller/ControllerConf.java` (modified, +73/-8)
```diff
@@ -28,9 +28,11 @@
 import java.util.Random;
 import java.util.concurrent.ConcurrentHashMap;
 import java.util.concurrent.TimeUnit;
+import java.util.function.LongSupplier;
 import java.util.stream.Collectors;
 import javax.annotation.Nullable;
 import org.apache.commons.configuration2.Configuration;
+import org.apache.commons.configuration2.ex.ConversionException;
 import org.apache.commons.lang3.StringUtils;
 import org.apache.helix.controller.rebalancer.strategy.AutoRebalanceStrategy;
 import org.apache.pinot.common.protocols.SegmentCompletionProtocol;
@@ -383,6 +385,26 @@ public static long getRandomInitialDelayInSeconds() {
   /// Match the stored raw table name exactly, including case, even when table lookup is case-insensitive.
   /// Percent-encode commas in directory URI paths as %2C.
   public static final String SEGMENT_UPLOAD_ALLOWED_SOURCES = "controller.segment.upload.allowedSources";
+  /// Maximum bytes for both the expanded metadata TAR (including framing) and the total extracted file size of
+  /// each batch segment upload. Defaults to 512 MiB. Larger batches return HTTP 413 and must be submitted as smaller
+  /// jobs or use a higher controller limit.
+  public static final String BATCH_SEGMENT_METADATA_MAX_EXPANDED_BYTES =
+      "controller.segment.upload.batch.metadata.max.expanded.bytes";
+  /// Maximum number of files and directories in each batch upload metadata TAR. Defaults to 100,000.
+  public static final String BATCH_SEGMENT_METADATA_MAX_ENTRIES =
+      "controller.segment.upload.batch.metadata.max.entries";
+  /// Maximum bytes for both the expanded TAR (including framing) and the total extracted file size of a single
+  /// metadata archive, including reingest and per-segment metadata within a batch. Defaults to 512 MiB.
+  public static final String SEGMENT_UPLOAD_METADATA_MAX_EXPANDED_BYTES =
+      "controller.segment.upload.metadata.max.expanded.bytes";
+  /// Maximum number of files and directories in each single segment metadata TAR. Defaults to 100,000.
+  public static final String SEGMENT_UPLOAD_METADATA_MAX_ENTRIES = "controller.segment.upload.metadata.max.entries";
+  /// Maximum bytes for both the expanded TAR (including framing) and the total extracted file size of a full
+  /// segment archive in SEGMENT or URI mode. Defaults to 16 GiB. Increase it if valid uploads return HTTP 413.
+  public static final String SEGMENT_UPLOAD_ARCHIVE_MAX_EXPANDED_BYTES =
+      "controller.segment.upload.archive.max.expanded.bytes";
+  /// Maximum number of files and directories in each full segment TAR. Defaults to 100,000.
+  public static final String SEGMENT_UPLOAD_ARCHIVE_MAX_ENTRIES = "controller.segment.upload.archive.max.entries";
   /// Positive maximum number of path components in a segment upload archive entry.
   public static final String SEGMENT_UPLOAD_ARCHIVE_MAX_PATH_DEPTH =
       "controller.segment.upload.archive.max.path.depth";
@@ -454,6 +476,12 @@ public static long getRandomInitialDelayInSeconds() {
   public static final String DEFAULT_REBALANCE_PRE_CHECKER =
       "org.apache.pinot.controller.helix.core.rebalance.DefaultRebalancePreChecker";
   public static final long DEFAULT_SEGMENT_UPLOAD_TIMEOUT_IN_MILLIS = 600_000L; // 10 minutes
+  public static final long DEFAULT_BATCH_SEGMENT_METADATA_MAX_EXPANDED_BYTES = 512L * 1024 * 1024;
+  public static final int DEFAULT_BATCH_SEGMENT_METADATA_MAX_ENTRIES = 100_000;
+  public static final long DEFAULT_SEGMENT_UPLOAD_METADATA_MAX_EXPANDED_BYTES = 512L * 1024 * 1024;
+  public static final int DEFAULT_SEGMENT_UPLOAD_METADATA_MAX_ENTRIES = 100_000;
+  public static final long DEFAULT_SEGMENT_UPLOAD_ARCHIVE_MAX_EXPANDED_BYTES = 16L * 1024 * 1024 * 1024;
+  public static final int DEFAULT_SEGMENT_UPLOAD_ARCHIVE_MAX_ENTRIES = 100_000;
   public static final int DEFAULT_SEGMENT_UPLOAD_ARCHIVE_MAX_PATH_DEPTH = 32;
   public static final int DEFAULT_SEGMENT_UPLOAD_ARCHIVE_MAX_ENTRY_NAME_LENGTH = 4_096;
   public static final long DEFAULT_SEGMENT_UPLOAD_ARCHIVE_MAX_PATH_WORK = 64L * 1024 * 1024;
@@ -1311,6 +1339,30 @@ public long getSegmentUploadTimeoutInMillis() {
     return getProperty(SEGMENT_UPLOAD_TIMEOUT_IN_MILLIS, DEFAULT_SEGMENT_UPLOAD_TIMEOUT_IN_MILLIS);
   }
 
+  public long getBatchSegmentMetadataMaxExpandedBytes() {
+    return getProperty(BATCH_SEGMENT_METADATA_MAX_EXPANDED_BYTES, DEFAULT_BATCH_SEGMENT_METADATA_MAX_EXPANDED_BYTES);
+  }
+
+  public int getBatchSegmentMetadataMaxEntries() {
+    return getProperty(BATCH_SEGMENT_METADATA_MAX_ENTRIES, DEFAULT_BATCH_SEGMENT_METADATA_MAX_ENTRIES);
+  }
+
+  public long getSegmentUploadMetadataMaxExpandedBytes() {
+    return getProperty(SEGMENT_UPLOAD_METADATA_MAX_EXPANDED_BYTES, DEFAULT_SEGMENT_UPLOAD_METADATA_MAX_EXPANDED_BYTES);
+  }
+
+  public int getSegmentUploadMetadataMaxEntries() {
+    return getProperty(SEGMENT_UPLOAD_METADATA_MAX_ENTRIES, DEFAULT_SEGMENT_UPLOAD_METADATA_MAX_ENTRIES);
+  }
+
+  public long getSegmentUploadArchiveMaxExpandedByte
```

**File**: `pinot-controller/src/main/java/org/apache/pinot/controller/api/resources/PinotSegmentUploadDownloadRestletResource.java` (modified, +35/-16)
```diff
@@ -83,8 +83,8 @@
 import org.apache.pinot.common.utils.FileUploadDownloadClient;
 import org.apache.pinot.common.utils.FileUploadDownloadClient.FileUploadType;
 import org.apache.pinot.common.utils.TarCompressionUtils;
+import org.apache.pinot.common.utils.TarCompressionUtils.ArchiveExtractionLimitException;
 import org.apache.pinot.common.utils.TarCompressionUtils.ArchivePathBudget;
-import org.apache.pinot.common.utils.TarCompressionUtils.ArchivePathLimitException;
 import org.apache.pinot.common.utils.URIUtils;
 import org.apache.pinot.common.utils.UploadedRealtimeSegmentName;
 import org.apache.pinot.common.utils.fetcher.SegmentFetcherFactory;
@@ -150,6 +150,7 @@ public class PinotSegmentUploadDownloadRestletResource {
   private static final Logger LOGGER = LoggerFactory.getLogger(PinotSegmentUploadDownloadRestletResource.class);
   private static final String TMP_DIR_PREFIX = "tmp-";
   private static final String ENCRYPTED_SUFFIX = "_encrypted";
+  private static final String ARCHIVE_LIMIT_RESPONSE = "Upload archive exceeds a configured byte, entry, or path limit";
 
   @Inject
   PinotHelixResourceManager _pinotHelixResourceManager;
@@ -354,7 +355,7 @@ private SuccessResponse uploadSegment(@Nullable String tableName, TableType tabl
         decryptFile(crypterClassNameInHeader, tempEncryptedFile, tempDecryptedFile);
       }
 
-      SegmentMetadata segmentMetadata = getSegmentMetadata(tempDecryptedFile, tempSegmentDir);
+      SegmentMetadata segmentMetadata = getSegmentMetadata(tempDecryptedFile, tempSegmentDir, uploadType);
 
       // Fetch segment name
       String segmentName = segmentMetadata.getName();
@@ -514,7 +515,7 @@ private SuccessResponse uploadReingestedSegment(String tableName, FormDataMultiP
       tempSegmentDir = new File(provider.getUntarredFileTempDir(), tempFileName);
 
       createSegmentFileFromMultipart(multiPart, tempTarFile);
-      SegmentMetadata segmentMetadata = getSegmentMetadata(tempTarFile, tempSegmentDir);
+      SegmentMetadata segmentMetadata = getSegmentMetadata(tempTarFile, tempSegmentDir, FileUploadType.METADATA);
       String segmentName = segmentMetadata.getName();
 
       String clientAddress = InetAddress.getByName(request.getRemoteAddr()).getHostName();
@@ -608,7 +609,7 @@ private SuccessResponse uploadSegments(String tableName, TableType tableType, Fo
     try {
       ArchivePathBudget pathBudget = newArchivePathBudget();
       Map<String, SegmentMetadataInfo> segmentsMetadataInfoMap =
-          createSegmentsMetadataInfoMap(multiPart, tempFiles, pathBudget);
+          createSegmentsMetadataInfoMap(multiPart, tempFiles, _controllerConf, pathBudget);
       LOGGER.info("Uploading segments in batch mode of size: {}", segmentsMetadataInfoMap.size());
       boolean copySegmentToFinalLocation = Boolean.parseBoolean(
           extractHttpHeader(headers, FileUploadDownloadClient.CustomHeaders.COPY_SEGMENT_TO_DEEP_STORE));
@@ -646,7 +647,7 @@ private SuccessResponse uploadSegments(String tableName, TableType tableType, Fo
           decryptFile(crypterClassNameInHeader, tempEncryptedFile, tempDecryptedFile);
         }
 
-        SegmentMetadata segmentMetadata = getSegmentMetadata(tempDecryptedFile, tempSegmentDir, pathBudget);
+        SegmentMetadata segmentMetadata = getSegmentMetadata(tempDecryptedFile, tempSegmentDir, uploadType, pathBudget);
         String segmentMetadataTableName =
             normalizeTableName(segmentMetadata.getTableName(), tableType, headers, "segment metadata table name");
         validateMatchingTableName(rawTableName, segmentMetadataTableName, "segment metadata table name");
@@ -924,20 +925,31 @@ private ArchivePathBudget newArchivePathBudget() {
   }
 
   @VisibleForTesting
-  SegmentMetadata getSegmentMetadata(File archive, File tempSegmentDir)
+  SegmentMetadata getSegmentMetadata(File archive, File tempSegmentDir, FileUploadType uploadType)
       throws Exception {
-    return getSegmentMetadata(archive, tempSegmentDir, newArchivePathBudget());
+    return getSegmentMetadata(archive, tempSegmentDir, uploadType, newArchivePathBudget());
   }
 
-  private static SegmentMetadata getSegmentMetadata(File archive, File tempSegmentDir, ArchivePathBudget pathBudget)
+  private SegmentMetadata getSegmentMetadata(File archive, File tempSegmentDir, FileUploadType uploadType,
+      ArchivePathBudget pathBudget)
       throws Exception {
+    boolean metadataOnly = uploadType == FileUploadType.METADATA;
+    long maxExpandedBytes = metadataOnly ? _controllerConf.getSegmentUploadMetadataMaxExpandedBytes()
+        : _controllerConf.getSegmentUploadArchiveMaxExpandedBytes();
+    int maxEntries = metadataOnly ? _controllerConf.getSegmentUploadMetadataMaxEntries()
+        : _controllerConf.getSegmentUploadArchiveMaxEntries();
     try {
-      return new DefaultMetadataExtractor().extractMetadata(archive, tempSegmentDir, pathBudget);
-    } catch (ArchivePathLimitException e) {
-      throw new ControllerApplicationException
```

**File**: `pinot-controller/src/test/java/org/apache/pinot/controller/ControllerConfTest.java` (modified, +32/-0)
```diff
@@ -335,6 +335,38 @@ public void testSegmentMetadataMaxEntryLimitBelowDefault() {
     expectThrows(IllegalStateException.class, conf::validateSegmentMetadataEntryLimits);
   }
 
+  @Test
+  public void testSegmentUploadArchiveLimitDefaults() {
+    ControllerConf conf = new ControllerConf();
+    conf.validateSegmentUploadArchiveLimits();
+    Assert.assertEquals(conf.getSegmentUploadMetadataMaxExpandedBytes(), 512L * 1024 * 1024);
+    Assert.assertEquals(conf.getSegmentUploadMetadataMaxEntries(), 100_000);
+    Assert.assertEquals(conf.getSegmentUploadArchiveMaxExpandedBytes(), 16L * 1024 * 1024 * 1024);
+    Assert.assertEquals(conf.getSegmentUploadArchiveMaxEntries(), 100_000);
+  }
+
+  @Test
+  public void testSegmentUploadArchiveLimitValidation() {
+    for (String key : List.of(ControllerConf.BATCH_SEGMENT_METADATA_MAX_EXPANDED_BYTES,
+        ControllerConf.BATCH_SEGMENT_METADATA_MAX_ENTRIES, ControllerConf.SEGMENT_UPLOAD_METADATA_MAX_EXPANDED_BYTES,
+        ControllerConf.SEGMENT_UPLOAD_METADATA_MAX_ENTRIES, ControllerConf.SEGMENT_UPLOAD_ARCHIVE_MAX_EXPANDED_BYTES,
+        ControllerConf.SEGMENT_UPLOAD_ARCHIVE_MAX_ENTRIES, ControllerConf.SEGMENT_UPLOAD_ARCHIVE_MAX_PATH_DEPTH,
+        ControllerConf.SEGMENT_UPLOAD_ARCHIVE_MAX_ENTRY_NAME_LENGTH,
+        ControllerConf.SEGMENT_UPLOAD_ARCHIVE_MAX_PATH_WORK)) {
+      ControllerConf conf = new ControllerConf(Map.of(key, 0));
+      IllegalStateException zero = expectThrows(IllegalStateException.class, conf::validateSegmentUploadArchiveLimits);
+      assertTrue(zero.getMessage().startsWith(key), zero.getMessage());
+
+      conf.setProperty(key, "invalid");
+      IllegalStateException malformed =
+          expectThrows(IllegalStateException.class, conf::validateSegmentUploadArchiveLimits);
+      assertTrue(malformed.getMessage().startsWith(key), malformed.getMessage());
+
+      conf.setProperty(key, 1);
+      conf.validateSegmentUploadArchiveLimits();
+    }
+  }
+
   @Test
   public void testSegmentUploadRejectOutOfRetentionDefault() {
     ControllerConf conf = new ControllerConf();
```

**File**: `pinot-controller/src/test/java/org/apache/pinot/controller/api/PinotSegmentUploadAuthorizationTest.java` (modified, +52/-0)
```diff
@@ -290,6 +290,58 @@ databaseHeaders, uploadParameters(DATABASE_TABLE_NAME), HttpClient.DEFAULT_SOCKE
     }
   }
 
+  @Test
+  public void testArchiveLimitsReturnHttp413()
+      throws Exception {
+    String baseUrl = getControllerBaseApiUrl();
+    HttpServer segmentServer = startSegmentServer(Map.of(SEGMENT_A, _segmentA), new AtomicInteger());
+    String httpSegmentUri = segmentUrl(segmentServer, SEGMENT_A);
+    String stagingSegmentUri = _segmentA.toURI().toString();
+    Response.Status limitStatus = Response.Status.REQUEST_ENTITY_TOO_LARGE;
+    _controllerConfig.setProperty(ControllerConf.SEGMENT_UPLOAD_ALLOWED_SOURCES,
+        segmentUrl(segmentServer, "") + "," + _testDir.toURI());
+    _controllerConfig.setProperty(ControllerConf.SEGMENT_UPLOAD_ARCHIVE_MAX_EXPANDED_BYTES, 1L);
+    _controllerConfig.setProperty(ControllerConf.SEGMENT_UPLOAD_METADATA_MAX_EXPANDED_BYTES, 1L);
+    try (FileUploadDownloadClient client = new FileUploadDownloadClient()) {
+      URI uploadUri = URI.create(baseUrl + "/segments");
+      URI v2UploadUri = URI.create(baseUrl + "/v2/segments");
+      for (URI uri : List.of(uploadUri, v2UploadUri)) {
+        assertHttpStatus(limitStatus, () -> uploadMultipart(client, uri, _segmentA, TABLE_A, List.of()));
+      }
+      assertHttpStatus(Response.Status.BAD_REQUEST,
+          () -> uploadJson(client, uploadUri, httpSegmentUri, TABLE_A, List.of()));
+      assertHttpStatus(limitStatus, () -> uploadJson(client, v2UploadUri, httpSegmentUri, TABLE_A, List.of()));
+      _controllerConfig.clearProperty(ControllerConf.SEGMENT_UPLOAD_ARCHIVE_MAX_EXPANDED_BYTES);
+
+      List<Header> metadataHeaders = List.of(
+          new BasicHeader(FileUploadDownloadClient.CustomHeaders.UPLOAD_TYPE, "METADATA"),
+          new BasicHeader(FileUploadDownloadClient.CustomHeaders.DOWNLOAD_URI, stagingSegmentUri),
+          new BasicHeader(FileUploadDownloadClient.CustomHeaders.COPY_SEGMENT_TO_DEEP_STORE, "true"));
+      for (String path : List.of("/v2/segments", "/segments/reingested")) {
+        assertHttpStatus(limitStatus,
+            () -> client.uploadSegmentMetadata(URI.create(baseUrl + path), SEGMENT_A, _segmentA, metadataHeaders,
+                uploadParameters(TABLE_A), HttpClient.DEFAULT_SOCKET_TIMEOUT_MS));
+      }
+
+      File batchTar = createBatchMetadataTar(_segmentA, SEGMENT_A, stagingSegmentUri);
+      URI batchUri = URI.create(baseUrl + "/segments/batchUpload");
+      List<Header> batchHeaders = List.of(new BasicHeader(FileUploadDownloadClient.CustomHeaders.UPLOAD_TYPE,
+          "METADATA"));
+      assertHttpStatus(limitStatus, () -> client.uploadSegmentMetadata(batchUri, batchTar.getName(), batchTar,
+          batchHeaders, uploadParameters(TABLE_A), HttpClient.DEFAULT_SOCKET_TIMEOUT_MS));
+      _controllerConfig.clearProperty(ControllerConf.SEGMENT_UPLOAD_METADATA_MAX_EXPANDED_BYTES);
+      _controllerConfig.setProperty(ControllerConf.BATCH_SEGMENT_METADATA_MAX_EXPANDED_BYTES, 1L);
+      assertHttpStatus(limitStatus, () -> client.uploadSegmentMetadata(batchUri, batchTar.getName(), batchTar,
+          batchHeaders, uploadParameters(TABLE_A), HttpClient.DEFAULT_SOCKET_TIMEOUT_MS));
+    } finally {
+      _controllerConfig.clearProperty(ControllerConf.SEGMENT_UPLOAD_ARCHIVE_MAX_EXPANDED_BYTES);
+      _controllerConfig.clearProperty(ControllerConf.SEGMENT_UPLOAD_METADATA_MAX_EXPANDED_BYTES);
+      _controllerConfig.clearProperty(ControllerConf.BATCH_SEGMENT_METADATA_MAX_EXPANDED_BYTES);
+      _controllerConfig.clearProperty(ControllerConf.SEGMENT_UPLOAD_ALLOWED_SOURCES);
+      segmentServer.stop(0);
+    }
+  }
+
   private void addTable(String tableName)
       throws Exception {
     Schema schema = new Schema.SchemaBuilder().setSchemaName(tableName)
```

**File**: `pinot-controller/src/test/java/org/apache/pinot/controller/api/resources/PinotSegmentUploadDownloadRestletResourceTest.java` (modified, +96/-29)
```diff
@@ -24,8 +24,11 @@
 import java.io.FileReader;
 import java.io.IOException;
 import java.io.InputStream;
+import java.io.OutputStream;
 import java.lang.reflect.Method;
 import java.net.URI;
+import java.nio.charset.StandardCharsets;
+import java.nio.file.Files;
 import java.util.ArrayList;
 import java.util.Arrays;
 import java.util.HashMap;
@@ -34,10 +37,12 @@
 import java.util.Set;
 import java.util.UUID;
 import java.util.stream.Collectors;
+import java.util.zip.GZIPInputStream;
 import javax.ws.rs.core.HttpHeaders;
 import javax.ws.rs.core.Response;
 import org.apache.commons.io.FileUtils;
 import org.apache.commons.lang3.tuple.Pair;
+import org.apache.pinot.common.utils.FileUploadDownloadClient.FileUploadType;
 import org.apache.pinot.common.utils.TarCompressionUtils;
 import org.apache.pinot.common.utils.TarCompressionUtils.ArchivePathBudget;
 import org.apache.pinot.controller.ControllerConf;
@@ -60,6 +65,7 @@
 import org.testng.annotations.AfterMethod;
 import org.testng.annotations.BeforeClass;
 import org.testng.annotations.BeforeMethod;
+import org.testng.annotations.DataProvider;
 import org.testng.annotations.Test;
 
 import static org.mockito.Mockito.doAnswer;
@@ -263,15 +269,77 @@ public void testGetSegmentMetadataRejectsArchiveAboveConfiguredPathDepth()
         new ControllerConf(Map.of(ControllerConf.SEGMENT_UPLOAD_ARCHIVE_MAX_PATH_DEPTH, "2"));
 
     ControllerApplicationException failure = expectThrows(ControllerApplicationException.class,
-        () -> resource.getSegmentMetadata(archive, outputDir));
+        () -> resource.getSegmentMetadata(archive, outputDir, FileUploadType.SEGMENT));
     assertEquals(failure.getResponse().getStatus(), Response.Status.REQUEST_ENTITY_TOO_LARGE.getStatusCode());
     File allowedDir = new File(outputDir, "segment/index");
     Assert.assertTrue(allowedDir.isDirectory());
     Assert.assertFalse(new File(allowedDir, "column").exists());
   }
 
-  @Test
-  public void testCreateSegmentsMetadataInfoMapRegistersTempFilesForCleanup()
+  @DataProvider
+  public Object[][] segmentArchiveLimits() {
+    return new Object[][]{
+        {FileUploadType.METADATA, ControllerConf.SEGMENT_UPLOAD_METADATA_MAX_EXPANDED_BYTES,
+            ControllerConf.SEGMENT_UPLOAD_METADATA_MAX_ENTRIES},
+        {FileUploadType.SEGMENT, ControllerConf.SEGMENT_UPLOAD_ARCHIVE_MAX_EXPANDED_BYTES,
+            ControllerConf.SEGMENT_UPLOAD_ARCHIVE_MAX_ENTRIES},
+        {FileUploadType.URI, ControllerConf.SEGMENT_UPLOAD_ARCHIVE_MAX_EXPANDED_BYTES,
+            ControllerConf.SEGMENT_UPLOAD_ARCHIVE_MAX_ENTRIES}
+    };
+  }
+
+  @Test(dataProvider = "segmentArchiveLimits")
+  public void testGetSegmentMetadataUsesUploadTypeArchiveLimits(FileUploadType uploadType, String bytesKey,
+      String entriesKey)
+      throws Exception {
+    File segmentDir = new File(_tempDir, SEGMENT_NAME);
+    FileUtils.writeStringToFile(new File(segmentDir, "metadata.properties"),
+        "segment.name=" + SEGMENT_NAME + "\nsegment.total.docs=0\n", StandardCharsets.UTF_8);
+    File archive = new File(_tempDir, "segment.tar.gz");
+    TarCompressionUtils.createCompressedTarFile(segmentDir, archive);
+    long expandedBytes;
+    try (InputStream input = new GZIPInputStream(Files.newInputStream(archive.toPath()))) {
+      expandedBytes = input.transferTo(OutputStream.nullOutputStream());
+    }
+
+    PinotSegmentUploadDownloadRestletResource resource = new PinotSegmentUploadDownloadRestletResource();
+    resource._controllerConf = new ControllerConf(Map.of(
+        ControllerConf.SEGMENT_UPLOAD_METADATA_MAX_EXPANDED_BYTES, 1,
+        ControllerConf.SEGMENT_UPLOAD_METADATA_MAX_ENTRIES, 1,
+        ControllerConf.SEGMENT_UPLOAD_ARCHIVE_MAX_EXPANDED_BYTES, 1,
+        ControllerConf.SEGMENT_UPLOAD_ARCHIVE_MAX_ENTRIES, 1));
+    resource._controllerConf.setProperty(bytesKey, expandedBytes);
+    resource._controllerConf.setProperty(entriesKey, 2);
+    assertEquals(resource.getSegmentMetadata(archive, new File(_tempDir, "accepted"), uploadType).getName(),
+        SEGMENT_NAME);
+
+    resource._controllerConf.setProperty(bytesKey, expandedBytes - 1);
+    ControllerApplicationException byteFailure = expectThrows(ControllerApplicationException.class,
+        () -> resource.getSegmentMetadata(archive, new File(_tempDir, "bytesRejected"), uploadType));
+    assertEquals(byteFailure.getResponse().getStatus(), Response.Status.REQUEST_ENTITY_TOO_LARGE.getStatusCode());
+    Assert.assertTrue(byteFailure.getMessage().contains("byte limit"), byteFailure.getMessage());
+
+    resource._controllerConf.setProperty(bytesKey, expandedBytes);
+    resource._controllerConf.setProperty(entriesKey, 1);
+    ControllerApplicationException entryFailure = expectThrows(ControllerApplicationException.class,
+        () -> resource.getSegmentMetadata(archive, new File(_tempDir, "entriesRejected"), uploadType));
+    assertEquals(entryFailure.getResponse().getStatus(), Response.Status.REQUEST_ENTITY_TOO_LARGE.getStatus
```

---

### Incident Patch 2: `2567a0c2` (2026-12-05)
**Commit Message**: Validate configured extension types before initialization (#20455)

* Validate configured extension types before initialization

* Remove unused parser lookups and cover extension type checks

* Validate analyzer argument types and cover custom extension construction

* Validate realtime offset reset handler types before initialization

**File**: `pinot-controller/src/main/java/org/apache/pinot/controller/validation/RealtimeOffsetAutoResetManager.java` (modified, +9/-5)
```diff
@@ -38,6 +38,7 @@
 import org.apache.pinot.spi.config.table.TableConfig;
 import org.apache.pinot.spi.stream.StreamConfig;
 import org.apache.pinot.spi.utils.IngestionConfigUtils;
+import org.apache.pinot.spi.utils.PinotReflectionUtils;
 import org.apache.pinot.spi.utils.builder.TableNameBuilder;
 import org.slf4j.Logger;
 import org.slf4j.LoggerFactory;
@@ -212,21 +213,24 @@ private RealtimeOffsetAutoResetHandler getOrConstructHandler(TableConfig tableCo
       return null;
     }
     try {
-      Class<?> clazz = Class.forName(className);
-      if (!RealtimeOffsetAutoResetHandler.class.isAssignableFrom(clazz)) {
+      Class<? extends RealtimeOffsetAutoResetHandler> clazz;
+      try {
+        clazz = PinotReflectionUtils.loadClassWithoutInitializing(className, RealtimeOffsetAutoResetHandler.class,
+            RealtimeOffsetAutoResetManager.class.getClassLoader());
+      } catch (ClassCastException e) {
         throw new ReflectiveOperationException("Custom handler must implement "
-            + RealtimeOffsetAutoResetHandler.class.getCanonicalName());
+            + RealtimeOffsetAutoResetHandler.class.getCanonicalName(), e);
       }
       try {
         // Preferred: no-arg constructor + explicit init()
-        handler = (RealtimeOffsetAutoResetHandler) clazz.getConstructor().newInstance();
+        handler = clazz.getConstructor().newInstance();
         handler.init(_llcRealtimeSegmentManager, _pinotHelixResourceManager);
       } catch (NoSuchMethodException e) {
         // Backward-compatibility fallback: 2-arg constructor (deprecated SPI contract).
         // Handlers compiled against the previous contract called init() from their own constructor.
         LOGGER.warn("Handler class {} has no no-arg constructor; falling back to deprecated 2-arg constructor. "
             + "Please migrate to a no-arg constructor + init() pattern.", className);
-        handler = (RealtimeOffsetAutoResetHandler) clazz.getConstructor(
+        handler = clazz.getConstructor(
             PinotLLCRealtimeSegmentManager.class, PinotHelixResourceManager.class)
             .newInstance(_llcRealtimeSegmentManager, _pinotHelixResourceManager);
       }
```

**File**: `pinot-controller/src/test/java/org/apache/pinot/controller/validation/RealtimeOffsetAutoResetManagerTest.java` (modified, +23/-0)
```diff
@@ -74,6 +74,8 @@ public class RealtimeOffsetAutoResetManagerTest {
   @Mock
   private RealtimeOffsetAutoResetHandler _mockHandler;
 
+  private static boolean _unrelatedHandlerTypeInitialized;
+
   private AutoCloseable _mocks;
   private RealtimeOffsetAutoResetManager _realtimeOffsetAutoResetManager;
   private ControllerConf _controllerConf;
@@ -178,6 +180,20 @@ public void testProcessTableWithRealtimeTableInvalidHandlerClass() {
     Assert.assertNull(handler);
   }
 
+  @Test
+  public void testRejectsAnUnrelatedHandlerTypeBeforeInitialization() {
+    TableConfig tableConfig = createTableConfigWithoutHandlerClass();
+    tableConfig.getIngestionConfig().getStreamIngestionConfig()
+        .setRealtimeOffsetAutoResetHandlerClass(UnrelatedHandlerType.class.getName());
+    when(_pinotHelixResourceManager.getTableConfig(REALTIME_TABLE_NAME)).thenReturn(tableConfig);
+
+    _realtimeOffsetAutoResetManager.processTable(REALTIME_TABLE_NAME,
+        _realtimeOffsetAutoResetManager.preprocess(new Properties()));
+
+    Assert.assertNull(_realtimeOffsetAutoResetManager.getTableHandler(REALTIME_TABLE_NAME));
+    Assert.assertFalse(_unrelatedHandlerTypeInitialized);
+  }
+
   @Test
   public void testProcessTableWithRealtimeTableValidHandler() {
     RealtimeOffsetAutoResetManager.Context context = _realtimeOffsetAutoResetManager.preprocess(_properties);
@@ -332,6 +348,13 @@ private TableConfig createTableConfigWithLegacyHandlerClass() {
     return tableConfig;
   }
 
+  /// Records initialization without implementing the handler interface.
+  private static class UnrelatedHandlerType {
+    static {
+      _unrelatedHandlerTypeInitialized = true;
+    }
+  }
+
   /// Test implementation of RealtimeOffsetAutoResetHandler for testing purposes
   public static class TestRealtimeOffsetAutoResetHandler implements RealtimeOffsetAutoResetHandler {
 
```

**File**: `pinot-segment-local/src/main/java/org/apache/pinot/segment/local/dedup/TableDedupMetadataManagerFactory.java` (modified, +4/-2)
```diff
@@ -28,6 +28,7 @@
 import org.apache.pinot.spi.data.Schema;
 import org.apache.pinot.spi.env.PinotConfiguration;
 import org.apache.pinot.spi.utils.CommonConstants.Server.Dedup;
+import org.apache.pinot.spi.utils.PinotReflectionUtils;
 import org.slf4j.Logger;
 import org.slf4j.LoggerFactory;
 
@@ -55,8 +56,9 @@ public static TableDedupMetadataManager create(PinotConfiguration instanceDedupC
       LOGGER.info("Creating TableDedupMetadataManager with class: {} for table: {}", metadataManagerClass,
           tableNameWithType);
       try {
-        metadataManager =
-            (TableDedupMetadataManager) Class.forName(metadataManagerClass).getConstructor().newInstance();
+        metadataManager = PinotReflectionUtils.loadClassWithoutInitializing(metadataManagerClass,
+                TableDedupMetadataManager.class, TableDedupMetadataManagerFactory.class.getClassLoader())
+            .getConstructor().newInstance();
       } catch (Exception e) {
         throw new RuntimeException(
             String.format("Caught exception while constructing TableDedupMetadataManager with class: %s for table: %s",
```

**File**: `pinot-segment-local/src/main/java/org/apache/pinot/segment/local/realtime/impl/invertedindex/MultiColumnRealtimeLuceneTextIndex.java` (modified, +0/-21)
```diff
@@ -395,27 +395,6 @@ private MutableRoaringBitmap getPinotDocIds(IndexSearcher indexSearcher, Mutable
     return actualDocIDs;
   }
 
-  private Constructor<QueryParserBase> getQueryParserWithStringAndAnalyzerTypeConstructor(String queryParserClassName)
-      throws ReflectiveOperationException {
-    // Fail-fast if the query parser is specified class is not QueryParseBase class
-    final Class<?> queryParserClass = Class.forName(queryParserClassName);
-    if (!QueryParserBase.class.isAssignableFrom(queryParserClass)) {
-      throw new ReflectiveOperationException("The specified lucene query parser class " + queryParserClassName
-          + " is not assignable from " + QueryParserBase.class.getName());
-    }
-    // Fail-fast if the query parser does not have the required constructor used by this class
-    try {
-      queryParserClass.getConstructor(String.class, Analyzer.class);
-    } catch (NoSuchMethodException ex) {
-      throw new NoSuchMethodException("The specified lucene query parser class " + queryParserClassName
-          + " is not assignable because the class does not have the required constructor method with parameter "
-          + "type [String.class, Analyzer.class]"
-      );
-    }
-
-    return (Constructor<QueryParserBase>) queryParserClass.getConstructor(String.class, Analyzer.class);
-  }
-
   public void commit() {
     if (!_reuseMutableIndex) {
       return;
```

**File**: `pinot-segment-local/src/main/java/org/apache/pinot/segment/local/realtime/impl/invertedindex/RealtimeLuceneTextIndex.java` (modified, +0/-21)
```diff
@@ -360,27 +360,6 @@ private MutableRoaringBitmap getPinotDocIds(IndexSearcher indexSearcher, Mutable
     return actualDocIDs;
   }
 
-  private Constructor<QueryParserBase> getQueryParserWithStringAndAnalyzerTypeConstructor(String queryParserClassName)
-          throws ReflectiveOperationException {
-    // Fail-fast if the query parser is specified class is not QueryParseBase class
-    final Class<?> queryParserClass = Class.forName(queryParserClassName);
-    if (!QueryParserBase.class.isAssignableFrom(queryParserClass)) {
-      throw new ReflectiveOperationException("The specified lucene query parser class " + queryParserClassName
-              + " is not assignable from " + QueryParserBase.class.getName());
-    }
-    // Fail-fast if the query parser does not have the required constructor used by this class
-    try {
-      queryParserClass.getConstructor(String.class, Analyzer.class);
-    } catch (NoSuchMethodException ex) {
-      throw new NoSuchMethodException("The specified lucene query parser class " + queryParserClassName
-              + " is not assignable because the class does not have the required constructor method with parameter "
-              + "type [String.class, Analyzer.class]"
-      );
-    }
-
-    return (Constructor<QueryParserBase>) queryParserClass.getConstructor(String.class, Analyzer.class);
-  }
-
   @Override
   public void commit() {
     if (!_reuseMutableIndex) {
```

**File**: `pinot-segment-local/src/main/java/org/apache/pinot/segment/local/segment/store/TextIndexUtils.java` (modified, +31/-36)
```diff
@@ -64,6 +64,7 @@
 import org.apache.pinot.spi.config.table.FieldConfig;
 import org.apache.pinot.spi.env.CommonsConfigurationUtils;
 import org.apache.pinot.spi.utils.CommonConstants;
+import org.apache.pinot.spi.utils.PinotReflectionUtils;
 import org.slf4j.Logger;
 import org.slf4j.LoggerFactory;
 
@@ -381,16 +382,17 @@ private static Analyzer getCustomAnalyzer(List<String> luceneAnalyzerClassArgs,
       argValues.add(parseSupportedTypeValues(luceneAnalyzerClassArgs.get(i), argClasses.get(i)));
     }
 
-    // Initialize the custom analyzer class with custom analyzer args
-    Class<?> luceneAnalyzerClass = Class.forName(luceneAnalyzerClassName);
-    if (!Analyzer.class.isAssignableFrom(luceneAnalyzerClass)) {
+    Class<? extends Analyzer> luceneAnalyzerClass;
+    try {
+      luceneAnalyzerClass = PinotReflectionUtils.loadClassWithoutInitializing(luceneAnalyzerClassName, Analyzer.class,
+          TextIndexUtils.class.getClassLoader());
+    } catch (ClassCastException e) {
       String exceptionMessage = "Custom analyzer must be a child of " + Analyzer.class.getCanonicalName();
       LOGGER.error(exceptionMessage);
-      throw new ReflectiveOperationException(exceptionMessage);
+      throw new ReflectiveOperationException(exceptionMessage, e);
     }
 
-    // Return a new instance of custom lucene analyzer class
-    return (Analyzer) luceneAnalyzerClass.getConstructor(argClasses.toArray(new Class<?>[0]))
+    return luceneAnalyzerClass.getConstructor(argClasses.toArray(new Class<?>[0]))
         .newInstance(argValues.toArray(new Object[0]));
   }
 
@@ -402,38 +404,31 @@ private static <T> T firstNotNull(T v1, T v2) {
     return v2;
   }
 
-  /// Parse the Java value type specified in the type string
-  /// @param valueTypeString FQCN of the value type class or the name of the primitive value type
-  /// @return Class object of the value type
+  /// Resolves the supported analyzer constructor argument type names.
+  /// @param valueTypeString Fully qualified class name for String or a boxed primitive, or a primitive's TYPE name
   /// @throws ClassNotFoundException when the value type is not supported
   public static Class<?> parseSupportedTypes(String valueTypeString)
       throws ClassNotFoundException {
-    try {
-      // Support both primitive types + class
-      switch (valueTypeString) {
-        case "java.lang.Byte.TYPE":
-          return Byte.TYPE;
-        case "java.lang.Short.TYPE":
-          return Short.TYPE;
-        case "java.lang.Integer.TYPE":
-          return Integer.TYPE;
-        case "java.lang.Long.TYPE":
-          return Long.TYPE;
-        case "java.lang.Float.TYPE":
-          return Float.TYPE;
-        case "java.lang.Double.TYPE":
-          return Double.TYPE;
-        case "java.lang.Boolean.TYPE":
-          return Boolean.TYPE;
-        case "java.lang.Character.TYPE":
-          return Character.TYPE;
-        default:
-          return Class.forName(valueTypeString);
-      }
-    } catch (ClassNotFoundException ex) {
-      LOGGER.error("Analyzer argument class type not found: " + valueTypeString);
-      throw ex;
-    }
+    return switch (valueTypeString) {
+      case "java.lang.String" -> String.class;
+      case "java.lang.Byte" -> Byte.class;
+      case "java.lang.Short" -> Short.class;
+      case "java.lang.Integer" -> Integer.class;
+      case "java.lang.Long" -> Long.class;
+      case "java.lang.Float" -> Float.class;
+      case "java.lang.Double" -> Double.class;
+      case "java.lang.Boolean" -> Boolean.class;
+      case "java.lang.Character" -> Character.class;
+      case "java.lang.Byte.TYPE" -> byte.class;
+      case "java.lang.Short.TYPE" -> short.class;
+      case "java.lang.Integer.TYPE" -> int.class;
+      case "java.lang.Long.TYPE" -> long.class;
+      case "java.lang.Float.TYPE" -> float.class;
+      case "java.lang.Double.TYPE" -> double.class;
+      case "java.lang.Boolean.TYPE" -> boolean.class;
+      case "java.lang.Character.TYPE" -> char.class;
+      default -> throw new ClassNotFoundException("Unsupported analyzer argument type: " + valueTypeString);
+    };
   }
 
   /// Attempt to coerce string into supported value type
@@ -506,7 +501,7 @@ public static Constructor<QueryParserBase> getQueryParserWithStringAndAnalyzerTy
       String queryParserClassName)
       throws ReflectiveOperationException {
     // Fail-fast if the query parser is specified class is not QueryParseBase class
-    Class<?> queryParserClass = Class.forName(queryParserClassName);
+    Class<?> queryParserClass = Class.forName(queryParserClassName, false, TextIndexUtils.class.getClassLoader());
     if (queryParserClass == QueryParser.class) {
       queryParserClass = BoundedRegexpQueryParser.class;
     } else if (queryParserClass == ComplexPhraseQueryParser.class) {
```

**File**: `pinot-segment-local/src/main/java/org/apache/pinot/segment/local/upsert/TableUpsertMetadataManagerFactory.java` (modified, +4/-2)
```diff
@@ -27,6 +27,7 @@
 import org.apache.pinot.spi.data.Schema;
 import org.apache.pinot.spi.env.PinotConfiguration;
 import org.apache.pinot.spi.utils.CommonConstants.Server.Upsert;
+import org.apache.pinot.spi.utils.PinotReflectionUtils;
 import org.slf4j.Logger;
 import org.slf4j.LoggerFactory;
 
@@ -54,8 +55,9 @@ public static TableUpsertMetadataManager create(PinotConfiguration instanceUpser
       LOGGER.info("Creating TableUpsertMetadataManager with class: {} for table: {}", metadataManagerClass,
           tableNameWithType);
       try {
-        metadataManager =
-            (TableUpsertMetadataManager) Class.forName(metadataManagerClass).getConstructor().newInstance();
+        metadataManager = PinotReflectionUtils.loadClassWithoutInitializing(metadataManagerClass,
+                TableUpsertMetadataManager.class, TableUpsertMetadataManagerFactory.class.getClassLoader())
+            .getConstructor().newInstance();
       } catch (Exception e) {
         throw new RuntimeException(
             String.format("Caught exception while constructing TableUpsertMetadataManager with class: %s for table: %s",
```

**File**: `pinot-segment-local/src/main/java/org/apache/pinot/segment/local/upsert/merger/PartialUpsertMergerFactory.java` (modified, +4/-2)
```diff
@@ -21,6 +21,7 @@
 import java.util.List;
 import org.apache.commons.lang3.StringUtils;
 import org.apache.pinot.spi.config.table.UpsertConfig;
+import org.apache.pinot.spi.utils.PinotReflectionUtils;
 
 
 public class PartialUpsertMergerFactory {
@@ -34,8 +35,9 @@ public static PartialUpsertMerger getPartialUpsertMerger(List<String> primaryKey
     // If a custom implementation is provided in config, initialize an implementation and return.
     if (StringUtils.isNotBlank(customMergerClassName)) {
       try {
-        Class<?> partialUpsertMergerClass = Class.forName(customMergerClassName);
-        return (PartialUpsertMerger) partialUpsertMergerClass.getConstructor(List.class, List.class, UpsertConfig.class)
+        return PinotReflectionUtils.loadClassWithoutInitializing(customMergerClassName, PartialUpsertMerger.class,
+                PartialUpsertMergerFactory.class.getClassLoader())
+            .getConstructor(List.class, List.class, UpsertConfig.class)
             .newInstance(primaryKeyColumns, comparisonColumns, upsertConfig);
       } catch (Exception e) {
         throw new RuntimeException(
```

#### Recent Merged Pull Requests:
- **PR #20463** (2026-12-04): Bump org.json:json from 20260719 to 20260814 (@dependabot[bot])
- **PR #20461** (2026-12-04): Bump software.amazon.awssdk:bom from 2.59.13 to 2.59.14 (@dependabot[bot])
- **PR #20458** (2026-12-05): Bound archive extraction for controller segment uploads (@xiangfu0)
- **PR #20455** (2026-12-05): Validate configured extension types before initialization (@xiangfu0)
- **PR #20454** (2026-12-04): Wait for query server readiness in failure detector test (@Jackie-Jiang)
- **PR #20453** (2026-12-03): Bump com.puppycrawl.tools:checkstyle from 14.4.0 to 14.5.0 (@dependabot[bot])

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

## X. Bound archive extraction for controller segment uploads

**RULE**:
When implementing operations in `pinot-common/src/main/java/org/apache/pinot/common/utils/TarCompressionUtils.java`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in apache/pinot. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `94cd9fbb`: Bound archive extraction for controller segment uploads. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Java data structures, boundary deserialization, API parsing, or resource lifecycles matching `pinot-common/src/main/java/org/apache/pinot/common/utils/TarCompressionUtils.java`.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Verified production-grade fix pattern:
import org.apache.commons.io.input.BoundedInputStream;
      return untar(fileIn, outputDir, NO_DISK_WRITE_RATE_LIMIT, -1, -1, pathBudget);
    }
  }

  /// Extracts a compressed TAR with positive limits on decompressed bytes and file/directory entries.
  /// The byte limit applies to both the TAR stream and the total size of the extracted files.
  public static List<File> untarWithLimits(File inputFile, File outputDir, long maxExpandedBytes, int maxEntries)
      throws IOException {
    return untarWithLimits(inputFile, outputDir, maxExpandedBytes, maxEntries, null);
  }

  /// Extracts a compressed TAR with byte and entry limits and an optional shared path budget.
  public static List<File> untarWithLimits(File inputFile, File outputDir, long maxExpandedBytes, int maxEntries,
      @Nullable ArchivePathBudget pathBudget)
      throws IOException {
    Preconditions.checkArgument(maxExpandedBytes > 0, "Archive byte limit must be positive");
    Preconditions.checkArgument(maxEntries > 0, "Archive entry limit must be positive");
    try (InputStream fileIn = Files.newInputStream(inputFile.toPath())) {
      return untar(fileIn, outputDir, NO_DISK_WRITE_RATE_LIMIT, maxExpandedBytes
```

**NEGATIVE CONSTRAINT**:
```java
// Induced defect failure mode:
      return untarWithRateLimiter(fileIn, outputDir, NO_DISK_WRITE_RATE_LIMIT, pathBudget);
    return untarWithRateLimiter(inputStream, outputDir, maxStreamRateInByte, null);
  private static List<File> untarWithRateLimiter(InputStream inputStream, File outputDir, long maxStreamRateInByte,
      @Nullable ArchivePathBudget pathBudget)
        TarArchiveInputStream tarIn = pathBudget == null ? new TarArchiveInputStream(compressorIn)
            : new PathBudgetTarInputStream(compressorIn, pathBudget)) {
      ArchiveEntry entry;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `94cd9fbb` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
