# Domain I — Content & Information Intelligence: Content & Information Intelligence: apache-pinot-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "apache-pinot-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T19:46:03.114Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-apache-pinot-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache-pinot-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T19:46:03.114Z`  
> **Learning ID**: `LEARN-EVO-apache-pinot-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), G (Architecture Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), E (Creative Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from apache-pinot-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/apache-pinot-learnings.md`  
> **Source**: github ([https://github.com/apache/pinot](https://github.com/apache/pinot))  
> **Source Version**: `8b7f5081`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-16T19:45:53.464Z  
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
> **Harvest Timestamp**: 2026-12-16T19:45:53.458Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `apache/pinot`
- **Description**: Apache Pinot: a real-time analytics database for low-latency SQL and vector search, serving user-facing and agent-facing applications
- **Primary Language / Ecosystem**: Java
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 6183 stars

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
- **Issue #20554** (2026-12-15): **Fix BIG_DECIMAL return type of GREATEST and LEAST with a small decimal operand**
  *Symptoms*: #18171 made `greatest`, `least`, `moduloOrZero`, `positiveModulo` and `negate` polymorphic. With a `DECIMAL` operand, the return type became a bare `DECIMAL`, which maps to `BIG_DECIMAL`.  A literal such as `1.0` is `DECIMAL(2, 1)`. So the planner typed `greatest(doubleExpr, 1.0)` as `BIG_DECIMAL`. But at run time, `RelToPlanNodeConverter#resolveDecimal` gives `DECIMAL(2, 1)` the `DOUBLE` type. The function then runs its `DOUBLE` implementation and returns a double. As a result: - The multi-stage engine returns a `BIG_DECIMAL` column that holds a double. - Code that uses the planned type gets a double where it expects a `BIG_DECIMAL`. For example, `CAST(greatest(x, 1.0) AS DOUBLE)` is planned as a cast from `BIG_DECIMAL`.  Before #18171, `greatest(doubleExpr, 1.0)` returned `DOUBLE`.  This change types a fractional `DECIMAL` operand (scale more than 0) with precision 30 or less as `DOUBLE`, the same limit as `resolveDecimal`. All other decimals stay `DECIMAL`: - A larger fractional decimal runs as `BIG_DECIMAL`. - A scale-zero decimal keeps decimal semantics in the enclosing arithmetic. If it were typed `INTEGER`, `greatest(intCol, CAST(3 AS DECIMAL(5, 0))) / 2` would divide as integers. Paired with `REAL`, the result would be `REAL`, which rounds large values.  **Behavior change:** the result type of `greatest(doubleCol, 1.0)` and similar expressions changes from `BIG_DECIMAL` back to `DOUBLE`. The value does not change. The broker decides the type, and the server function l

- **Issue #20538** (2026-12-12): **Preserve realtime stream metadata errors**
  *Symptoms*: Fixes #18935. Pinot 1.5.1 ships only the Kafka 3 plugin for Kafka ingestion. Configuring the `kafka40` factory on 1.5.1 throws `ClassNotFoundException` before the controller contacts Kafka. [Issue investigation](https://github.com/apache/pinot/issues/18935#issuecomment-7344357646)  `master` already ships the Kafka 4 plugin. This fix preserves the original exception when a stream consumer factory is missing, so the controller reports the factory, table, and topic. [Kafka 4 packaging change](https://github.com/apache/pinot/pull/20112)  ### How to reproduce  Start stock Pinot 1.5.1 and Kafka 4.0.0, create the `pinot-test` topic, and upload the issue’s schema with `POST /schemas`. Submit the issue’s `kafka40` config with `POST /tables` and observe HTTP 500 with `"error": null`. Change only the factory to `kafka30` and retry to get HTTP 200 and an initial realtime segment.  ### Tests  The missing-factory regression failed on unpatched `master` with a null error message and passed with the fix. All 16 targeted JDK 25 tests passed, along with controller Spotless, Checkstyle, and license checks. 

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

### Incident Patch 1: `825456a9` (2026-12-16)
**Commit Message**: Withhold error messages from the broker response when row-level security applies (#20560)

* Withhold error messages from the broker response when row-level security applies

An error message can quote a row: a scalar function that throws is reported with its
arguments, a cast with the string it could not parse. The principal writes the query, so
it can make an expression fail on purpose. The servers already evaluate expressions only
on the rows the row filter allows, so no known path quotes a hidden row; this is a second
line of defense that keeps row data out of the message altogether.

When row-column-level auth is on and row filters apply to a query, every error in its
response keeps its code and gets a message that names the request id. The original
messages go to the broker log. A message that is only the default message of its code is
kept.

- Single-stage: doHandleRequest redacts the response, which also covers IN_SUBQUERY
  subqueries. A query that throws is answered with a redacted error response instead of
  the exception's message; a WebApplicationException is still thrown.
- Multi-stage: handleRequest redacts the response, which already carries every failure
  but a We

**File**: `pinot-broker/src/main/java/org/apache/pinot/broker/requesthandler/BaseSingleStageBrokerRequestHandler.java` (modified, +41/-0)
```diff
@@ -454,10 +454,51 @@ public CompileResult(BrokerResponse errorOrLiteralOnlyBrokerResponse) {
     }
   }
 
+  /// Handles one single-stage query. Every single-stage query runs through this method: [#handleRequest] calls it, and
+  /// an `IN_SUBQUERY` subquery, which runs as a query of its own, calls it directly. The subquery runs while the outer
+  /// query is compiled, before the outer query has row filters attached, so this is where its errors get redacted.
+  ///
+  /// When row-level security applies to the query, its error messages are withheld, see
+  /// [RlsResponseUtils#redactErrorMessages]. That includes a query that fails with an exception: most failures come
+  /// back as an error in the response, but some, such as a timeout, a termination or a failed scatter, leave as an
+  /// exception, which the REST resource answers with its message. Such an exception is replaced by one without the
+  /// details, see [RlsResponseUtils#getRedactedException]. The query still fails the same way: the REST resource
+  /// answers with HTTP 500, and an `IN_SUBQUERY` subquery reports the same error code to the outer query. A
+  /// [WebApplicationException] is always thrown as it is: it is an HTTP error the broker wrote on purpose, such as the
+  /// 403 for a table the principal may not read, the client depends on its status, and its message describes the
+  /// request, not a row.
+  ///
+  /// For an exception, only the options of the request can say whether row filters apply, as there is no response to
+  /// carry the `rlsFiltersApplied` flag. The row filters go into the options of the server query, which are those of
+  /// the request unless a rewrite gave the server query options of its own; an exception such a query throws keeps
+  /// its message.
   protected BrokerResponse doHandleRequest(long requestId, String query, SqlNodeAndOptions sqlNodeAndOptions,
       JsonNode request, @Nullable RequesterIdentity requesterIdentity, RequestContext requestContext,
       @Nullable HttpHeaders httpHeaders, AccessControl accessControl, boolean queryWasLogged)
       throws Exception {
+    BrokerResponse brokerResponse;
+    try {
+      brokerResponse = doHandleRequestWithoutRedaction(requestId, query, sqlNodeAndOptions, request, requesterIdentity,
+          requestContext, httpHeaders, accessControl, queryWasLogged);
+    } catch (Exception e) {
+      if (!_enableRowColumnLevelAuth || e instanceof WebApplicationException
+          || !RlsResponseUtils.hasRowFilters(sqlNodeAndOptions.getOptions())) {
+        throw e;
+      }
+      throw RlsResponseUtils.getRedactedException(requestId, e);
+    }
+    if (_enableRowColumnLevelAuth) {
+      // The options are read after the query ran, because the handler attaches the row filters while it runs.
+      RlsResponseUtils.redactErrorMessages(requestId, sqlNodeAndOptions.getOptions(), brokerResponse);
+    }
+    return brokerResponse;
+  }
+
+  private BrokerResponse doHandleRequestWithoutRedaction(long requestId, String query,
+      SqlNodeAndOptions sqlNodeAndOptions, JsonNode request, @Nullable RequesterIdentity requesterIdentity,
+      RequestContext requestContext, @Nullable HttpHeaders httpHeaders, AccessControl accessControl,
+      boolean queryWasLogged)
+      throws Exception {
     boolean materializedViewRefresh = GrpcRequesterIdentity.isMaterializedViewRefresh(requesterIdentity);
     if (materializedViewRefresh && _enableRowColumnLevelAuth) {
       // A Minion's policy cannot establish which rows or columns the view creator may materialize.
```

**File**: `pinot-broker/src/main/java/org/apache/pinot/broker/requesthandler/MultiStageBrokerRequestHandler.java` (modified, +16/-0)
```diff
@@ -321,10 +321,26 @@ public void shutDown() {
     _queryDispatcher.shutdown();
   }
 
+  /// Handles one multi-stage query. When row-level security applies to the query, its error messages are withheld,
+  /// see [RlsResponseUtils#redactErrorMessages]. Every failure but a [WebApplicationException] comes back as an error
+  /// in the response, so the response is all there is to redact. The query is compiled with the options of the
+  /// request, so they hold its row filters even when it failed after they were attached.
   @Override
   protected BrokerResponse handleRequest(long requestId, String query, SqlNodeAndOptions sqlNodeAndOptions,
       JsonNode request, @Nullable RequesterIdentity requesterIdentity, RequestContext requestContext,
       HttpHeaders httpHeaders, AccessControl accessControl) {
+    BrokerResponse brokerResponse =
+        handleRequestWithoutRedaction(requestId, query, sqlNodeAndOptions, requesterIdentity, requestContext,
+            httpHeaders);
+    if (_enableRowColumnLevelAuth) {
+      RlsResponseUtils.redactErrorMessages(requestId, sqlNodeAndOptions.getOptions(), brokerResponse);
+    }
+    return brokerResponse;
+  }
+
+  private BrokerResponse handleRequestWithoutRedaction(long requestId, String query,
+      SqlNodeAndOptions sqlNodeAndOptions, @Nullable RequesterIdentity requesterIdentity,
+      RequestContext requestContext, HttpHeaders httpHeaders) {
     try {
       BrokerResponse brokerResponse = handleRequestThrowing(requestId, query, sqlNodeAndOptions, requesterIdentity,
           requestContext, httpHeaders);
```

**File**: `pinot-broker/src/main/java/org/apache/pinot/broker/requesthandler/RlsResponseUtils.java` (modified, +118/-1)
```diff
@@ -18,17 +18,29 @@
  */
 package org.apache.pinot.broker.requesthandler;
 
+import java.util.ArrayList;
 import java.util.List;
+import java.util.Map;
+import javax.annotation.Nullable;
 import org.apache.pinot.common.response.BrokerResponse;
 import org.apache.pinot.common.response.broker.BrokerResponseNative;
 import org.apache.pinot.common.response.broker.BrokerResponseNativeV2;
 import org.apache.pinot.common.response.broker.BrokerResponseNativeV2.StatKey;
+import org.apache.pinot.common.response.broker.QueryProcessingException;
+import org.apache.pinot.spi.exception.QueryErrorCode;
+import org.apache.pinot.spi.exception.QueryException;
+import org.apache.pinot.sql.parsers.rewriter.RlsUtils;
+import org.slf4j.Logger;
+import org.slf4j.LoggerFactory;
 
 
-/// Response handling for queries with a row-level security (RLS) filter.
+/// Response handling for queries with a row-level security (RLS) filter: it hides the stats that show the layout of
+/// the whole table, and it withholds the error messages, which can quote a row.
 ///
 /// Stateless and thread-safe.
 public class RlsResponseUtils {
+  private static final Logger LOGGER = LoggerFactory.getLogger(RlsResponseUtils.class);
+
   /// The multi-stage stats that show the layout of the whole table.
   private static final List<StatKey> TABLE_LAYOUT_STAT_KEYS = List.of(StatKey.TOTAL_DOCS,
       StatKey.NUM_SEGMENTS_QUERIED, StatKey.NUM_SEGMENTS_PROCESSED, StatKey.NUM_SEGMENTS_MATCHED,
@@ -69,4 +81,109 @@ public static void hideTableLayoutStats(BrokerResponse brokerResponse) {
       }
     }
   }
+
+  /// Withholds the error messages of the response to a query that RLS applies to. The caller checks that the broker
+  /// enables row-column-level auth.
+  ///
+  /// An error message says what failed, and when an expression failed on a row it quotes the row: a scalar function
+  /// that throws is reported with its arguments, a cast with the string it could not parse, a date function with the
+  /// text it could not parse. The principal writes the query, so it can make an expression fail on purpose, and a
+  /// message must never quote a row the principal is not allowed to see. The servers evaluate the expressions of a
+  /// query only on the rows its row filter allows, and the broker rejects cross-table functions under row filters, so
+  /// no known path does that today. This method is a second line of defense, for a path that is missed now or opened
+  /// by a later change: it keeps the data out of the message altogether.
+  ///
+  /// RLS applies when the response says that row filters were applied or the query options hold an
+  /// [RlsUtils#extractRlsFilters(Map)] entry. Both engines write the entry into the options map of the request for
+  /// every table the principal has row filters on, so the entry is there even when the query failed after the filters
+  /// were attached and the error response does not have the flag set.
+  ///
+  /// Each error keeps its code, and its message is replaced by one that names the request. The original messages go
+  /// to the broker log under the request id, where an administrator can find them. A message that is only the default
+  /// message of its code says nothing about the data and is kept, which also leaves the shared responses of
+  /// [BrokerResponseNative] unchanged. A replacement is a new [QueryProcessingException], because the broker shares
+  /// some of them between requests.
+  ///
+  /// @param requestId the request the response answers, named in the replacement messages and in the log
+  /// @param queryOptions the options of the query as the request handler left them, if any
+  /// @param brokerResponse the response to the query, whose error list is changed in place
+  public static void redactErrorMessages(long requestId, @Nullable Map<String, String> queryOptions,
+      BrokerResponse brokerResponse) {
+    // Checked first, because most responses have no errors and the options would otherwise be scanned for each one.
+    List<QueryProcessingException> exceptions = brokerResponse.getExceptions();
+    if (exceptions == null || exceptions.isEmpty()) {
+      return;
+    }
+    if (!brokerResponse.getRLSFiltersApplied() && !hasRowFilters(queryOptions)) {
+      return;
+    }
+    List<String> withheld = null;
+    for (int i = 0; i < exceptions.size(); i++) {
+      QueryProcessingException exception = exceptions.get(i);
+      int errorCode = exception.getErrorCode();
+      QueryErrorCode queryErrorCode = getQueryErrorCode(errorCode);
+      if (queryErrorCode != null && queryErrorCode.getDefaultMessage().equals(exception.getMessage())) {
+        continue;
+      }
+      if (withheld == null) {
+        withheld = new ArrayList<>();
+      }
+      withheld.add(exception.toString());
+      exceptions.set(i, new QueryProcessingException(errorCode, getRedactedMessage(requestId, errorCode,
+          queryErrorCode)));
+    }
+    if (withheld != null) {
+      LOGGER.info("Reques
```

**File**: `pinot-broker/src/test/java/org/apache/pinot/broker/requesthandler/BaseSingleStageBrokerRequestHandlerTest.java` (modified, +132/-0)
```diff
@@ -38,6 +38,7 @@
 import java.util.concurrent.atomic.AtomicReference;
 import java.util.function.BiConsumer;
 import java.util.function.Consumer;
+import java.util.regex.Pattern;
 import javax.annotation.Nullable;
 import javax.ws.rs.WebApplicationException;
 import javax.ws.rs.core.Response;
@@ -123,6 +124,7 @@
 import org.slf4j.MDC;
 import org.testng.Assert;
 import org.testng.annotations.AfterMethod;
+import org.testng.annotations.DataProvider;
 import org.testng.annotations.Test;
 
 import static org.mockito.ArgumentMatchers.any;
@@ -2072,6 +2074,136 @@ protected BrokerResponseNative processBrokerRequest(long requestId,
     };
   }
 
+  /// What a server reports when a scalar function fails: the function and its arguments, which are the values of the
+  /// row it failed on.
+  private static final String LEAKING_ERROR = "Query execution error on: Server_1 Caught exception while invoking "
+      + "method: fromDateTime with arguments: [California, yyyy]";
+  private static final String ROW_FILTER = "level > 0";
+  /// The end of every message the broker writes in place of an error message, but for the request id and the period.
+  private static final String WITHHELD = ": error details are withheld because row-level security applies to this "
+      + "query. An administrator can find them in the broker log under request id ";
+
+  /// Drives the single-stage pipeline (compile, authorize, attach the row filters, route) and fails the query the way
+  /// a server does. The error must come back without the row values.
+  @Test
+  public void testRowFilteredQueryErrorsCarryNoRowValues()
+      throws Exception {
+    BrokerResponse response =
+        newLeakingRlsHandler(true, List.of(ROW_FILTER)).handleRequest("SELECT ts FROM faroEvents LIMIT 10");
+
+    assertTrue(response.getRLSFiltersApplied());
+    assertEquals(response.getExceptions().size(), 1);
+    QueryProcessingException error = response.getExceptions().get(0);
+    assertEquals(error.getErrorCode(), QueryErrorCode.QUERY_EXECUTION.getId());
+    assertEquals(error.getMessage(), "QueryExecutionError" + withheldFrom(response));
+  }
+
+  /// Without row filters, or with row-column-level auth off, errors and exceptions keep their message.
+  @DataProvider
+  public Object[][] unredactedQueries() {
+    return new Object[][]{
+        {"no row filters", true, List.of()},
+        {"row-column-level auth off", false, List.of(ROW_FILTER)},
+    };
+  }
+
+  @Test(dataProvider = "unredactedQueries")
+  public void testUnfilteredQueryErrorsKeepTheirMessage(String name, boolean enableRls, List<String> rowFilters)
+      throws Exception {
+    BrokerResponse response =
+        newLeakingRlsHandler(enableRls, rowFilters).handleRequest("SELECT ts FROM faroEvents LIMIT 10");
+
+    assertFalse(response.getRLSFiltersApplied(), name);
+    assertEquals(response.getExceptions().size(), 1, name);
+    assertEquals(response.getExceptions().get(0).getMessage(), LEAKING_ERROR, name);
+  }
+
+  /// Fails the query with an exception that leaves `doHandleRequest` instead of an error in the response. The REST
+  /// resource would answer it with HTTP 500 and its message, so the handler throws one without the details instead,
+  /// which still fails the call. No such exception is known to quote a row today; the message here stands in for one
+  /// that does.
+  @Test
+  public void testRowFilteredQueryExceptionsCarryNoRowValues() {
+    BaseSingleStageBrokerRequestHandler handler = newThrowingRlsHandler(true, List.of(ROW_FILTER));
+
+    RuntimeException thrown =
+        expectThrows(RuntimeException.class, () -> handler.handleRequest("SELECT ts FROM faroEvents LIMIT 10"));
+
+    // The original carries no error code, and neither does its replacement, so the caller falls back to its own.
+    assertEquals(thrown.getClass(), RuntimeException.class);
+    assertNull(thrown.getCause());
+    String message = thrown.getMessage();
+    assertTrue(message.matches(Pattern.quote("Query failed" + WITHHELD) + "\\d+\\."), message);
+  }
+
+  @Test(dataProvider = "unredactedQueries")
+  public void testUnfilteredQueryExceptionsAreThrown(String name, boolean enableRls, List<String> rowFilters) {
+    BaseSingleStageBrokerRequestHandler handler = newThrowingRlsHandler(enableRls, rowFilters);
+
+    IllegalStateException thrown = expectThrows(IllegalStateException.class,
+        () -> handler.handleRequest("SELECT ts FROM faroEvents LIMIT 10"));
+
+    assertEquals(thrown.getMessage(), LEAKING_ERROR, name);
+  }
+
+  /// An `IN_SUBQUERY` subquery fails the outer query with its error in the message, whether the subquery returns
+  /// the error or throws it.
+  @DataProvider
+  public Object[][] subqueryFailures() {
+    return new Object[][]{
+        {"returned", false, "Caught exception while executing subquery: ", "QueryExecutionError"},
+        {"thrown", true, "QueryExecutionError: ", "Query failed"},
+    };
+  }
+
+  /// An `IN_SUBQUERY` subquery runs while the o
```

**File**: `pinot-broker/src/test/java/org/apache/pinot/broker/requesthandler/MultiStageBrokerRequestHandlerTest.java` (modified, +99/-0)
```diff
@@ -45,6 +45,7 @@
 import org.apache.pinot.common.proto.Broker;
 import org.apache.pinot.common.response.BrokerResponse;
 import org.apache.pinot.common.response.broker.BrokerResponseNativeV2;
+import org.apache.pinot.common.response.broker.QueryProcessingException;
 import org.apache.pinot.common.response.broker.ResultTable;
 import org.apache.pinot.common.utils.DataSchema;
 import org.apache.pinot.common.utils.DataSchema.ColumnDataType;
@@ -109,6 +110,7 @@
 import org.mockito.MockedConstruction;
 import org.mockito.Mockito;
 import org.testng.Assert;
+import org.testng.annotations.DataProvider;
 import org.testng.annotations.Test;
 
 import static org.mockito.ArgumentMatchers.any;
@@ -128,6 +130,7 @@
 import static org.testng.Assert.assertEquals;
 import static org.testng.Assert.assertNotNull;
 import static org.testng.Assert.assertNull;
+import static org.testng.Assert.assertTrue;
 import static org.testng.Assert.expectThrows;
 
 
@@ -968,6 +971,102 @@ public void testAllLeafStagesEmptyReducerWithJoin() {
     assertEquals(rows.get(0)[0], 0L);
   }
 
+  /// What a leaf stage reports when a scalar function fails: the function and its arguments, which are the values of
+  /// the row it failed on.
+  private static final String LEAKING_ERROR = "Received error query execution result block: {200=Caught exception "
+      + "while invoking method: fromDateTime with arguments: [California, yyyy]}";
+  private static final long FAILING_REQUEST_ID = 4242L;
+
+  @DataProvider
+  public Object[][] failureModes() {
+    return new Object[][]{
+        {"errors returned in the response", false},
+        {"exception thrown after the row filters were attached", true},
+    };
+  }
+
+  /// The handler attaches the row filters to the query options before planning, so a query that fails afterwards has
+  /// them in its options whether it returns its errors or throws them. A thrown error has no `rlsFiltersApplied` flag
+  /// on the response built from it, so that case is the one the options have to carry.
+  @Test(dataProvider = "failureModes")
+  public void testRowFilteredQueryErrorsCarryNoRowValues(String name, boolean thrown)
+      throws Exception {
+    BrokerResponse response = runFailingQuery(true, true, thrown);
+
+    assertEquals(response.getExceptions().size(), 1, name);
+    QueryProcessingException error = response.getExceptions().get(0);
+    assertEquals(error.getErrorCode(), QueryErrorCode.QUERY_EXECUTION.getId(), name);
+    assertEquals(error.getMessage(), "QueryExecutionError: error details are withheld because row-level security "
+        + "applies to this query. An administrator can find them in the broker log under request id 4242.", name);
+  }
+
+  /// Without row filters, or with row-column-level auth off, the error keeps its message, including the row values.
+  @DataProvider
+  public Object[][] unredactedQueries() {
+    return new Object[][]{
+        {"no row filters, errors returned", true, false, false},
+        {"no row filters, exception thrown", true, false, true},
+        {"row-column-level auth off, errors returned", false, true, false},
+        {"row-column-level auth off, exception thrown", false, true, true},
+    };
+  }
+
+  @Test(dataProvider = "unredactedQueries")
+  public void testUnfilteredQueryErrorsKeepTheirMessage(String name, boolean rowColumnLevelAuth, boolean rowFiltered,
+      boolean thrown)
+      throws Exception {
+    BrokerResponse response = runFailingQuery(rowColumnLevelAuth, rowFiltered, thrown);
+
+    assertEquals(response.getExceptions().size(), 1, name);
+    String message = response.getExceptions().get(0).getMessage();
+    assertTrue(message.contains(LEAKING_ERROR), name + ": " + message);
+  }
+
+  /// Sends `SELECT 1` through `handleRequest` of a handler whose `handleRequestThrowing` stands in for a query that
+  /// got its row filters attached (when `rowFiltered`) and then failed on a row, either returning the error or
+  /// throwing it.
+  private static BrokerResponse runFailingQuery(boolean rowColumnLevelAuth, boolean rowFiltered, boolean thrown)
+      throws Exception {
+    PinotConfiguration config = new PinotConfiguration();
+    config.setProperty(MultiStageQueryRunner.KEY_OF_QUERY_RUNNER_HOSTNAME, "localhost");
+    config.setProperty(MultiStageQueryRunner.KEY_OF_QUERY_RUNNER_PORT, Integer.toString(NetUtils.findOpenPort()));
+    config.setProperty(CommonConstants.Broker.CONFIG_OF_BROKER_ENABLE_ROW_COLUMN_LEVEL_AUTH, rowColumnLevelAuth);
+    BrokerQueryEventListenerFactory.init(config);
+    BrokerMetrics.register(mock(BrokerMetrics.class));
+    // The handler never dispatches, so a mock dispatcher keeps it from opening a mailbox server.
+    try (MockedConstruction<QueryDispatcher> ignored = mockConstruction(QueryDispatcher.class)) {
+      MultiStageBrokerRequestHandler handler = new MultiStageBrokerRequestHandler(config, "testBrokerId",
+          new BrokerRequestIdGenerator(), mock(RoutingManager.class), new AllowAllAcc
```

**File**: `pinot-broker/src/test/java/org/apache/pinot/broker/requesthandler/RlsResponseUtilsTest.java` (modified, +210/-0)
```diff
@@ -18,15 +18,225 @@
  */
 package org.apache.pinot.broker.requesthandler;
 
+import java.util.HashMap;
+import java.util.List;
+import java.util.Map;
+import java.util.concurrent.TimeoutException;
+import javax.annotation.Nullable;
 import org.apache.pinot.common.datatable.StatMap;
+import org.apache.pinot.common.response.BrokerResponse;
+import org.apache.pinot.common.response.broker.BrokerResponseNative;
 import org.apache.pinot.common.response.broker.BrokerResponseNativeV2;
 import org.apache.pinot.common.response.broker.BrokerResponseNativeV2.StatKey;
+import org.apache.pinot.common.response.broker.QueryProcessingException;
+import org.apache.pinot.spi.exception.BadQueryRequestException;
+import org.apache.pinot.spi.exception.QueryErrorCode;
+import org.apache.pinot.spi.exception.QueryException;
+import org.apache.pinot.sql.parsers.rewriter.RlsUtils;
+import org.testng.annotations.DataProvider;
 import org.testng.annotations.Test;
 
 import static org.testng.Assert.assertEquals;
+import static org.testng.Assert.assertFalse;
+import static org.testng.Assert.assertNotSame;
+import static org.testng.Assert.assertNull;
+import static org.testng.Assert.assertSame;
+import static org.testng.Assert.assertTrue;
 
 
 public class RlsResponseUtilsTest {
+  private static final long REQUEST_ID = 4242L;
+  // What a failed scalar function reports: the values of the row are its arguments.
+  private static final String ROW_VALUE = "California";
+  private static final String LEAKING_MESSAGE = "Query execution error on: Server_1 Caught exception while invoking "
+      + "method: fromDateTime with arguments: [" + ROW_VALUE + ", yyyy]";
+  private static final String WITHHELD = ": error details are withheld because row-level security applies to this "
+      + "query. An administrator can find them in the broker log under request id 4242.";
+  private static final Map<String, String> RLS_OPTIONS =
+      Map.of(RlsUtils.buildRlsFilterKey("mytable"), "( tenant = 7 )", "timeoutMs", "1000");
+  private static final Map<String, String> PLAIN_OPTIONS = Map.of("timeoutMs", "1000");
+
+  @DataProvider
+  public Object[][] withoutRowFilters() {
+    return new Object[][]{
+        {"no filter option", PLAIN_OPTIONS},
+        {"no options", null},
+    };
+  }
+
+  @Test(dataProvider = "withoutRowFilters")
+  public void testRedactErrorMessagesKeepsMessagesWithoutRowFilters(String name,
+      @Nullable Map<String, String> options) {
+    BrokerResponseNative response = new BrokerResponseNative(QueryErrorCode.QUERY_EXECUTION, LEAKING_MESSAGE);
+    QueryProcessingException before = response.getExceptions().get(0);
+
+    RlsResponseUtils.redactErrorMessages(REQUEST_ID, options, response);
+
+    assertSame(response.getExceptions().get(0), before, name);
+    assertTrue(before.getMessage().contains(ROW_VALUE), name);
+  }
+
+  /// The flag covers a query whose row filters went into the options of an inner query, such as gapfill.
+  @DataProvider
+  public Object[][] withRowFilters() {
+    return new Object[][]{
+        {"filter option, flag not set", RLS_OPTIONS, false},
+        {"flag set, no filter option", PLAIN_OPTIONS, true},
+        {"flag set, no options", null, true},
+    };
+  }
+
+  @Test(dataProvider = "withRowFilters")
+  public void testRedactErrorMessagesReplacesEveryMessageAndKeepsEveryCode(String name,
+      @Nullable Map<String, String> options, boolean flag) {
+    BrokerResponseNative response = new BrokerResponseNative(QueryErrorCode.QUERY_EXECUTION, LEAKING_MESSAGE);
+    response.addException(new QueryProcessingException(QueryErrorCode.EXECUTION_TIMEOUT,
+        "Timed out on Server_2 while evaluating fromDateTime(" + ROW_VALUE + ")"));
+    response.setRLSFiltersApplied(flag);
+
+    RlsResponseUtils.redactErrorMessages(REQUEST_ID, options, response);
+
+    List<QueryProcessingException> exceptions = response.getExceptions();
+    assertEquals(exceptions.size(), 2, name);
+    assertEquals(exceptions.get(0).getErrorCode(), QueryErrorCode.QUERY_EXECUTION.getId(), name);
+    assertEquals(exceptions.get(0).getMessage(), "QueryExecutionError" + WITHHELD, name);
+    assertEquals(exceptions.get(1).getErrorCode(), QueryErrorCode.EXECUTION_TIMEOUT.getId(), name);
+    assertEquals(exceptions.get(1).getMessage(), "ExecutionTimeoutError" + WITHHELD, name);
+  }
+
+  @Test
+  public void testRedactErrorMessagesKeepsAMessageThatIsOnlyTheDefaultMessageOfItsCode() {
+    BrokerResponseNative response = new BrokerResponseNative(QueryErrorCode.TABLE_DOES_NOT_EXIST);
+    response.addException(new QueryProcessingException(QueryErrorCode.QUERY_EXECUTION, LEAKING_MESSAGE));
+    QueryProcessingException defaultOnly = response.getExceptions().get(0);
+
+    RlsResponseUtils.redactErrorMessages(REQUEST_ID, RLS_OPTIONS, response);
+
+    assertSame(response.getExceptions().get(0), defaultOnly);
+    assertEquals(defaultOnly.getMessage(), QueryErrorCode.TABLE_DOES_NOT_EXIST.getDefaultMessage());
+    assertEquals(re
```

**File**: `pinot-integration-tests/src/test/java/org/apache/pinot/integration/tests/RowLevelSecurityIntegrationTest.java` (modified, +34/-0)
```diff
@@ -381,6 +381,40 @@ public void testUserFilterDoesNotRunOnHiddenRows(boolean useMultiStageQueryEngin
     }
   }
 
+  /// A function that fails on a row reports the row: `fromDateTime` quotes the text it could not parse, here the
+  /// `DestStateName` of the row. The query fails on a row the principal may see, so the message would quote a visible
+  /// value; the broker withholds it anyway, because it cannot tell which values a message quotes.
+  @Test(dataProvider = "useBothQueryEngines")
+  public void testErrorMessagesCarryNoRowValuesForPrincipalWithRowFilters(boolean useMultiStageQueryEngine)
+      throws Exception {
+    setUseMultiStageQueryEngine(useMultiStageQueryEngine);
+    String query =
+        "SELECT fromDateTime(DestStateName, 'yyyy') FROM mytable WHERE DestStateName = 'California' LIMIT 1";
+
+    // Without row filters the message quotes the row. The query holds the value in single quotes, so the
+    // double-quoted form can only come from the error.
+    JsonNode adminResponse = queryBroker(query, AUTH_HEADER);
+    assertFalse(adminResponse.get("rlsFiltersApplied").asBoolean());
+    JsonNode adminError = firstError(adminResponse);
+    assertTrue(adminError.get("message").asText().contains("\"California\""), adminError.toString());
+
+    JsonNode userResponse = queryBroker(query, AUTH_HEADER_USER);
+    assertTrue(userResponse.get("rlsFiltersApplied").asBoolean(), userResponse.toString());
+    JsonNode userError = firstError(userResponse);
+    assertEquals(userError.get("errorCode").asInt(), adminError.get("errorCode").asInt(), userResponse.toString());
+    String message = userError.get("message").asText();
+    assertFalse(message.contains("California"), message);
+    assertTrue(message.endsWith(": error details are withheld because row-level security applies to this query. An "
+        + "administrator can find them in the broker log under request id " + userResponse.get("requestId").asText()
+        + "."), message);
+  }
+
+  private static JsonNode firstError(JsonNode response) {
+    JsonNode exceptions = response.get("exceptions");
+    assertTrue(exceptions != null && !exceptions.isEmpty(), "Expected the query to fail, got " + response);
+    return exceptions.get(0);
+  }
+
   /// Returns whether the JSON tree holds a field with the given name at any depth.
   private static boolean containsField(JsonNode node, String fieldName) {
     if (node == null) {
```

---

### Incident Patch 2: `0681a032` (2026-12-16)
**Commit Message**: Add an OFFLINE upsert table to the batch quickstart (#20559)

* Add an OFFLINE upsert table to the batch quickstart

The batch quickstart now loads upsertOrders, an OFFLINE upsert table with a delete
column, snapshot and metadataTTL. Its 3 daily segments cover updates in the same and in
later segments, out-of-order rows, a delete, and keys that expire. The quickstart prints
the latest row of each order, and the quickstart CI job checks those rows and the total
row count.

* Keep the upsertOrders quickstart result independent of segment load order

No quickstart showed an OFFLINE upsert table. With a 1 day metadataTTL, the server
would expire orders during the demo once OFFLINE tables remove expired keys, and the
result would then depend on segment push order and on restarts. A 7 day TTL covers the
3 days of data, so no order expires. The README now describes what master does, and
the count query uses SET skipUpsert=true. Relates to #20391.

* Clarify the upsertOrders README

Say that OFFLINE snapshots and metadataTTL key removal need #20391, say what an
expired order looks like, and split the 2 sample queries so each can be pasted.

* Add more segments, updates and deletes to the u

**File**: `.github/workflows/scripts/.pinot_quickstart.sh` (modified, +17/-0)
```diff
@@ -330,6 +330,23 @@ wait_for_query 8000 \
   '(.exceptions | length) == 0 and (.resultTable.rows | length) == 1' \
   'timestamp index generated columns on airlineStats' || PASS=0
 
+# OFFLINE upsert: one row per order with its latest status, deleted orders hidden, and every row with skipUpsert
+wait_for_query 8000 \
+  'select orderId, status from upsertOrders order by orderId limit 20' \
+  '(.exceptions | length) == 0 and .resultTable.rows == [["o1","DELIVERED"],["o10","PLACED"],["o12","SHIPPED"],["o14","PACKED"],["o2","SHIPPED"],["o3","PACKED"],["o5","PLACED"],["o6","SHIPPED"],["o7","PLACED"],["o8","PLACED"],["o9","PLACED"]]' \
+  'latest row of each order on upsertOrders' || PASS=0
+
+# o10 is deleted on day three and placed again on day five: the visible row must be the day-five one
+wait_for_query 8000 \
+  "select updatedAt from upsertOrders where orderId = 'o10'" \
+  '(.exceptions | length) == 0 and .resultTable.rows == [[1767578400000]]' \
+  'reinserted order o10 on upsertOrders' || PASS=0
+
+wait_for_query 8000 \
+  'SET skipUpsert=true; select count(*) from upsertOrders' \
+  '(.exceptions | length) == 0 and .resultTable.rows[0][0] == 36' \
+  'all rows of upsertOrders with skipUpsert' || PASS=0
+
 cleanup "${PID}"
 if [ "${PASS}" -eq 0 ]; then
   echo 'Batch Quickstart failed: see the query check failures above.'
```

**File**: `pinot-tools/src/main/java/org/apache/pinot/tools/QuickStartBase.java` (modified, +1/-0)
```diff
@@ -90,6 +90,7 @@ public abstract class QuickStartBase {
       "examples/batch/billing",
       "examples/batch/fineFoodReviews",
       "examples/batch/testUnnest",
+      "examples/batch/upsertOrders",
       // Star Schema Benchmark tables, used by the multi-stage engine sample queries.
       "examples/batch/ssb/customer",
       "examples/batch/ssb/dates",
```

**File**: `pinot-tools/src/main/java/org/apache/pinot/tools/Quickstart.java` (modified, +13/-0)
```diff
@@ -176,6 +176,7 @@ public void runSampleQueries(QuickstartRunner runner)
     runJsonIndexQueries(runner);
     runComplexTypeQueries(runner);
     runTimestampIndexQueries(runner);
+    runUpsertQueries(runner);
     if (hasTables(runner, "fineFoodReviews")) {
       runVectorQueryExamples(runner);
     }
@@ -260,6 +261,18 @@ private void runComplexTypeQueries(QuickstartRunner runner)
             + "limit 10");
   }
 
+  private void runUpsertQueries(QuickstartRunner runner)
+      throws Exception {
+    if (!hasTables(runner, "upsertOrders")) {
+      return;
+    }
+    printStatus(Color.YELLOW, "***** OFFLINE upsert *****");
+    runAndPrintQuery(runner, "Latest row of each order; deleted orders are hidden",
+        "select orderId, status, updatedAt from upsertOrders order by orderId limit 20");
+    runAndPrintQuery(runner, "All rows of all orders, including the replaced and deleted ones",
+        "SET skipUpsert=true; select count(*) from upsertOrders");
+  }
+
   private void runTimestampIndexQueries(QuickstartRunner runner)
       throws Exception {
     if (!hasTables(runner, "airlineStats")) {
```

**File**: `pinot-tools/src/main/resources/examples/batch/upsertOrders/ingestionJobSpec.yaml` (added, +46/-0)
```diff
@@ -0,0 +1,46 @@
+#
+# Licensed to the Apache Software Foundation (ASF) under one
+# or more contributor license agreements.  See the NOTICE file
+# distributed with this work for additional information
+# regarding copyright ownership.  The ASF licenses this file
+# to you under the Apache License, Version 2.0 (the
+# "License"); you may not use this file except in compliance
+# with the License.  You may obtain a copy of the License at
+#
+#   http://www.apache.org/licenses/LICENSE-2.0
+#
+# Unless required by applicable law or agreed to in writing,
+# software distributed under the License is distributed on an
+# "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
+# KIND, either express or implied.  See the License for the
+# specific language governing permissions and limitations
+# under the License.
+#
+
+executionFrameworkSpec:
+  name: 'standalone'
+  segmentGenerationJobRunnerClassName: 'org.apache.pinot.plugin.ingestion.batch.standalone.SegmentGenerationJobRunner'
+  segmentTarPushJobRunnerClassName: 'org.apache.pinot.plugin.ingestion.batch.standalone.SegmentTarPushJobRunner'
+  segmentUriPushJobRunnerClassName: 'org.apache.pinot.plugin.ingestion.batch.standalone.SegmentUriPushJobRunner'
+  segmentMetadataPushJobRunnerClassName: 'org.apache.pinot.plugin.ingestion.batch.standalone.SegmentMetadataPushJobRunner'
+jobType: SegmentCreationAndTarPush
+inputDirURI: 'examples/batch/upsertOrders/rawdata'
+includeFileNamePattern: 'glob:**/*.csv'
+outputDirURI: 'examples/batch/upsertOrders/segments'
+overwriteOutput: true
+pinotFSSpecs:
+  - scheme: file
+    className: org.apache.pinot.spi.filesystem.LocalPinotFS
+recordReaderSpec:
+  dataFormat: 'csv'
+  className: 'org.apache.pinot.plugin.inputformat.csv.CSVRecordReader'
+  configClassName: 'org.apache.pinot.plugin.inputformat.csv.CSVRecordReaderConfig'
+tableSpec:
+  tableName: 'upsertOrders'
+  schemaURI: 'http://localhost:9000/tables/upsertOrders/schema'
+  tableConfigURI: 'http://localhost:9000/tables/upsertOrders'
+pinotClusterSpecs:
+  - controllerURI: 'http://localhost:9000'
+pushJobSpec:
+  pushAttempts: 2
+  pushRetryIntervalMillis: 1000
```

**File**: `pinot-tools/src/main/resources/examples/batch/upsertOrders/rawdata/orders_day2.csv` (added, +7/-0)
```diff
@@ -0,0 +1,7 @@
+orderId,customerId,status,amount,deleted,updatedAt
+o1,c1,PACKED,120.0,false,1767315600000
+o4,c1,CANCELLED,300.0,true,1767319200000
+o5,c4,PLACED_LATE,15.25,false,1767227400000
+o6,c2,PACKED,99.99,false,1767322800000
+o12,c8,PLACED,210.0,false,1767326400000
+o15,c7,PACKED,150.0,false,1767319200000
```

**File**: `pinot-tools/src/main/resources/examples/batch/upsertOrders/rawdata/orders_day3.csv` (added, +9/-0)
```diff
@@ -0,0 +1,9 @@
+orderId,customerId,status,amount,deleted,updatedAt
+o1,c1,SHIPPED,120.0,false,1767402000000
+o6,c2,SHIPPED,99.99,false,1767405600000
+o9,c5,PLACED,42.0,false,1767409200000
+o10,c6,CANCELLED,75.0,true,1767402000000
+o11,c7,PLACED,18.5,false,1767405600000
+o11,c7,CANCELLED,18.5,true,1767412800000
+o13,c6,PLACED,33.0,false,1767416400000
+o15,c7,SHIPPED,150.0,false,1767409200000
```

**File**: `pinot-tools/src/main/resources/examples/batch/upsertOrders/rawdata/orders_day4.csv` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+orderId,customerId,status,amount,deleted,updatedAt
+o1,c1,OUT_FOR_DELIVERY,120.0,false,1767488400000
+o12,c8,SHIPPED,210.0,false,1767492000000
+o13,c6,CANCELLED,33.0,true,1767495600000
+o14,c9,PLACED,64.0,false,1767499200000
```

**File**: `pinot-tools/src/main/resources/examples/batch/upsertOrders/rawdata/orders_day5.csv` (added, +7/-0)
```diff
@@ -0,0 +1,7 @@
+orderId,customerId,status,amount,deleted,updatedAt
+o1,c1,DELIVERED,120.0,false,1767574800000
+o10,c6,PLACED,75.0,false,1767578400000
+o12,c8,CANCELLED,210.0,true,1767420000000
+o13,c6,PACKED,33.0,false,1767488400000
+o14,c9,PACKED,64.0,false,1767582000000
+o15,c7,CANCELLED,150.0,true,1767585600000
```

---

### Incident Patch 3: `86f265ff` (2026-12-15)
**Commit Message**: Build file-backed Arrow IPC segments one record batch at a time (#20551)

Scan each Arrow record batch once for statistics and once for indexing, keeping document IDs consistent across batches.
Reuse UTF-8 buffers and cache strings from small dictionaries within a per-file memory budget.

**File**: `pinot-plugins/pinot-input-format/pinot-arrow/src/main/java/org/apache/pinot/plugin/inputformat/arrow/ArrowColumnReader.java` (modified, +34/-6)
```diff
@@ -32,6 +32,7 @@
 import org.apache.arrow.vector.VarBinaryVector;
 import org.apache.arrow.vector.VarCharVector;
 import org.apache.arrow.vector.complex.ListVector;
+import org.apache.arrow.vector.util.ReusableByteArray;
 import org.apache.pinot.spi.data.readers.ColumnReader;
 import org.apache.pinot.spi.data.readers.MultiValueResult;
 import org.apache.pinot.spi.utils.PinotDataType;
@@ -52,18 +53,22 @@
 ///   `DECIMAL256`, `LARGEVARCHAR` / `LARGEVARBINARY` / fixed-size binary, and complex types (Map, Struct, Union) —
 ///   reports `null` and is read through the generic [#getValue(int)] accessor
 ///
-/// [#getValue(int)] delegates to [ArrowToPinotTypeConverter] and returns the same canonical JDK types as the row-major
+/// [#getValue(int)] returns the same canonical JDK types as the row-major
 /// path ([ArrowRecordExtractor]) — e.g. `Boolean` for `Bool`, `Map<String, Object>` for Struct / Map, `Object[]` for
 /// List variants, and `LocalDate` / `LocalTime` / `Timestamp` (or the raw epoch value under `extractRawTimeValues`)
 /// for temporal types.
 ///
 /// This class is not thread-safe.
 public class ArrowColumnReader implements ColumnReader {
+  // Don't pin the largest outlier for the lifetime of an in-memory column reader.
+  private static final int MAX_RETAINED_UTF8_SCRATCH_BYTES = 64 * 1024;
   private final String _columnName;
   private final FieldVector _vector;
   private final int _totalDocs;
   private final boolean _isSingleValue;
   private final boolean _extractRawTimeValues;
+  @Nullable
+  private ReusableByteArray _utf8Scratch;
 
   /// Construct an ArrowColumnReader for the given vector, surfacing converted (non-raw) temporal
   /// values — equivalent to [#ArrowColumnReader(String, FieldVector, boolean)] with
@@ -83,9 +88,13 @@ public ArrowColumnReader(String columnName, FieldVector vector) {
   ///        via the generic [#getValue(int)] path rather than canonical JDK temporal types,
   ///        mirroring `ArrowRecordExtractorConfig.EXTRACT_RAW_TIME_VALUES` on the row-major path
   public ArrowColumnReader(String columnName, FieldVector vector, boolean extractRawTimeValues) {
+    this(columnName, vector, extractRawTimeValues, vector.getValueCount());
+  }
+
+  ArrowColumnReader(String columnName, FieldVector vector, boolean extractRawTimeValues, int totalDocs) {
     _columnName = columnName;
     _vector = vector;
-    _totalDocs = vector.getValueCount();
+    _totalDocs = totalDocs;
     _isSingleValue = !(vector instanceof ListVector);
     _extractRawTimeValues = extractRawTimeValues;
   }
@@ -119,6 +128,9 @@ public boolean isNull(int docId) {
   public Object getValue(int docId)
       throws IOException {
     checkBounds(docId);
+    if (_vector instanceof VarCharVector strings) {
+      return readUtf8(strings, docId);
+    }
     Object value = _vector.getObject(docId);
     if (value == null) {
       return null;
@@ -184,13 +196,29 @@ public BigDecimal getBigDecimal(int docId)
   public String getString(int docId)
       throws IOException {
     checkBounds(docId);
-    if (_vector instanceof VarCharVector) {
-      byte[] bytes = ((VarCharVector) _vector).get(docId);
-      return bytes == null ? null : new String(bytes, StandardCharsets.UTF_8);
+    if (_vector instanceof VarCharVector strings) {
+      return readUtf8(strings, docId);
     }
     throw typeMismatch("STRING");
   }
 
+  @Nullable
+  final String readUtf8(VarCharVector strings, int index) {
+    if (strings.isNull(index)) {
+      return null;
+    }
+    if (_utf8Scratch == null) {
+      _utf8Scratch = new ReusableByteArray();
+    }
+    strings.read(index, _utf8Scratch);
+    byte[] bytes = _utf8Scratch.getBuffer();
+    int length = (int) _utf8Scratch.getLength();
+    if (bytes.length > MAX_RETAINED_UTF8_SCRATCH_BYTES) {
+      _utf8Scratch = null;
+    }
+    return new String(bytes, 0, length, StandardCharsets.UTF_8);
+  }
+
   @Override
   public byte[] getBytes(int docId)
       throws IOException {
@@ -392,7 +420,7 @@ private void requireListVector()
     }
   }
 
-  private void checkBounds(int docId) {
+  final void checkBounds(int docId) {
     if (docId < 0 || docId >= _totalDocs) {
       throw new IndexOutOfBoundsException(
           "docId " + docId + " is out of range [0, " + _totalDocs + ") for column " + _columnName);
```

**File**: `pinot-plugins/pinot-input-format/pinot-arrow/src/main/java/org/apache/pinot/plugin/inputformat/arrow/ArrowFileColumnReaderFactory.java` (modified, +43/-8)
```diff
@@ -18,6 +18,7 @@
  */
 package org.apache.pinot.plugin.inputformat.arrow;
 
+import com.google.common.base.Preconditions;
 import java.io.File;
 import java.io.IOException;
 import java.util.Collections;
@@ -26,36 +27,38 @@
 import java.util.Set;
 import javax.annotation.Nullable;
 import org.apache.pinot.spi.data.Schema;
+import org.apache.pinot.spi.data.readers.BatchColumnReaderFactory;
 import org.apache.pinot.spi.data.readers.ColumnReader;
-import org.apache.pinot.spi.data.readers.ColumnReaderFactory;
 
 
-/// [ColumnReaderFactory] backed by an Apache Arrow IPC file on disk.
+/// [BatchColumnReaderFactory] backed by an Apache Arrow IPC file on disk.
 ///
 /// File-specialised companion to [ArrowColumnReaderFactory] (which takes a caller-managed
 /// reader): this class opens and owns the file, the [org.apache.arrow.vector.ipc.ArrowFileReader],
 /// and a private allocator sized by [#CONFIG_ALLOCATOR_LIMIT], all wrapped in a
 /// [BatchedArrowFileSource], and closes them on [#close].
 ///
 /// **Memory model — one record batch resident.** See [BatchedArrowFileSource] for the
-/// batch-bounded reading model and its read-amplification trade-off; the per-column [BatchedArrowColumnReader] s
-/// created here share that source's single batch cursor. A pathological
+/// batch-bounded reading model. [#scanBatches] serves all selected columns from the resident batch;
+/// the whole-column readers also share the same cursor. A pathological
 /// single oversized batch is bounded by [#CONFIG_ALLOCATOR_LIMIT], which throws a catchable
 /// Arrow `OutOfMemoryException` at the ceiling rather than exhausting the heap.
+/// Initialization reads the schema and footer, not the record batches. A malformed record batch
+/// can therefore fail on a later read or during segment building rather than during initialization.
 ///
 /// [#getAvailableColumns()] reports the columns actually present in the Arrow source. A
 /// target-schema column that is NOT present is absent from that set, and [#getColumnReader(String)] returns `null` for
 /// it; supplying schema-evolution defaults for such
 /// columns is the columnar build driver's responsibility.
 ///
-/// Dictionary-encoded columns are supported; see [BatchedArrowFileSource] for how each batch
-/// is decoded against its bound dictionary.
+/// The file must remain unchanged across passes. See [BatchedArrowFileSource] for dictionary lookup
+/// and the lifetime of decoded values.
 ///
-/// This class is not thread-safe. `@SuppressWarnings("serial")`: [ColumnReaderFactory]
+/// This class is not thread-safe. `@SuppressWarnings("serial")`: [BatchColumnReaderFactory]
 /// is [java.io.Serializable] by SPI contract, but this factory holds non-serializable Arrow
 /// handles and is never serialized.
 @SuppressWarnings("serial")
-public class ArrowFileColumnReaderFactory implements ColumnReaderFactory {
+public class ArrowFileColumnReaderFactory implements BatchColumnReaderFactory {
 
   /// Default allocator limit when no `configs` override is supplied. Matches
   /// [ArrowRecordReaderConfig#DEFAULT_ALLOCATOR_LIMIT] so users get the same
@@ -169,6 +172,38 @@ public Map<String, ColumnReader> getAllColumnReaders() {
     return Collections.unmodifiableMap(_columnReaders);
   }
 
+  /// Batch scans read the file directly. Subclasses may customize the whole-column readers, so
+  /// they must explicitly opt in if their batch scans expose the same values.
+  @Override
+  public boolean supportsBatchScan() {
+    return getClass() == ArrowFileColumnReaderFactory.class;
+  }
+
+  @Override
+  public int scanBatches(Set<String> columns, ColumnBatchConsumer consumer)
+      throws IOException {
+    requireInitialized();
+    int totalDocs = 0;
+    for (int batch = 0; batch < _source.numBatches(); batch++) {
+      int rows = _source.loadBatch(batch);
+      if (rows == 0) {
+        continue;
+      }
+      for (String column : columns) {
+        Preconditions.checkState(_columnReaders.containsKey(column), "Failed to find column reader for column: %s",
+            column);
+        _source.visitColumn(column, totalDocs, consumer);
+      }
+      totalDocs = Math.addExact(totalDocs, rows);
+    }
+    return totalDocs;
+  }
+
+  long bytesRead() {
+    requireInitialized();
+    return _source.bytesRead();
+  }
+
   private void requireInitialized() {
     if (!_initialized) {
       throw new IllegalStateException("ArrowFileColumnReaderFactory must be initialized before use");
```

**File**: `pinot-plugins/pinot-input-format/pinot-arrow/src/main/java/org/apache/pinot/plugin/inputformat/arrow/BatchedArrowColumnReader.java` (modified, +19/-16)
```diff
@@ -19,6 +19,7 @@
 package org.apache.pinot.plugin.inputformat.arrow;
 
 import java.io.IOException;
+import java.io.UncheckedIOException;
 import java.math.BigDecimal;
 import javax.annotation.Nullable;
 import org.apache.arrow.vector.FieldVector;
@@ -35,29 +36,27 @@
 /// peak resident memory is one batch (see [BatchedArrowFileSource]).
 ///
 /// Random access (`getXxx(docId)`) seeks to the owning batch and reads it. The value type is derived from the column's
-/// (decoded) Arrow [Field], so it needs no batch load. The column-major segment build consumes each column to
-/// completion (by ascending docId), one column at a time.
+/// (decoded) Arrow [Field], so it needs no batch load.
 ///
 /// The per-batch delegate is invalidated when the shared source moves to another batch (whether this reader advanced
 /// it or a different one did); [#delegate(int)] documents why and rebuilds it. Interleaving readers therefore stays
-/// correct (it just re-loads batches); the build never interleaves.
+/// correct even across batch scans.
 ///
 /// This class is not thread-safe.
 public class BatchedArrowColumnReader implements ColumnReader {
   private final BatchedArrowFileSource _source;
   private final String _columnName;
   private final boolean _extractRawTimeValues;
-  private final int _totalDocs;
   private final Field _effectiveField;
 
   private int _delegateBatchIdx = -1;
+  private long _delegateGeneration;
   private ArrowColumnReader _delegate;
 
   BatchedArrowColumnReader(BatchedArrowFileSource source, String columnName) {
     _source = source;
     _columnName = columnName;
     _extractRawTimeValues = source.extractRawTimeValues();
-    _totalDocs = source.getTotalDocs();
     _effectiveField = source.effectiveField(columnName);
   }
 
@@ -76,19 +75,20 @@ public PinotDataType getValueType() {
 
   @Override
   public int getTotalDocs() {
-    return _totalDocs;
+    try {
+      return _source.getTotalDocs();
+    } catch (IOException e) {
+      throw new UncheckedIOException("Failed reading row count for column " + _columnName, e);
+    }
   }
 
   // Random access seeks to the owning batch and reads it.
   @Override
-  public boolean isNull(int docId) {
+  public boolean isNull(int docId)
+      throws IOException {
     checkBounds(docId);
     int batchIdx = _source.batchIndexForDoc(docId);
-    try {
-      return delegate(batchIdx).isNull(localRow(docId, batchIdx));
-    } catch (IOException e) {
-      throw new RuntimeException("Failed reading column " + _columnName + " at doc " + docId, e);
-    }
+    return delegate(batchIdx).isNull(localRow(docId, batchIdx));
   }
 
   @Override
@@ -222,10 +222,11 @@ private ArrowColumnReader delegate(int batchIdx)
     // source has since been moved to a different batch (another reader advanced the cursor) — the
     // delegate wraps the source's current-batch vector, which is refilled (raw) or released
     // (decoded) once the source loads a different batch.
-    if (_delegate == null || _delegateBatchIdx != batchIdx || _source.loadedBatchIdx() != batchIdx) {
+    if (_delegate == null || _delegateBatchIdx != batchIdx || _delegateGeneration != _source.batchGeneration()) {
       FieldVector vector = _source.columnVector(_columnName, batchIdx);
       _delegate = new ArrowColumnReader(_columnName, vector, _extractRawTimeValues);
       _delegateBatchIdx = batchIdx;
+      _delegateGeneration = _source.batchGeneration();
     }
     return _delegate;
   }
@@ -234,10 +235,12 @@ private int localRow(int docId, int batchIdx) {
     return docId - _source.batchStartDoc(batchIdx);
   }
 
-  private void checkBounds(int docId) {
-    if (docId < 0 || docId >= _totalDocs) {
+  private void checkBounds(int docId)
+      throws IOException {
+    int totalDocs = _source.getTotalDocs();
+    if (docId < 0 || docId >= totalDocs) {
       throw new IndexOutOfBoundsException(
-          "docId " + docId + " is out of range [0, " + _totalDocs + ") for column " + _columnName);
+          "docId " + docId + " is out of range [0, " + totalDocs + ") for column " + _columnName);
     }
   }
 
```

**File**: `pinot-plugins/pinot-input-format/pinot-arrow/src/main/java/org/apache/pinot/plugin/inputformat/arrow/BatchedArrowFileSource.java` (modified, +121/-49)
```diff
@@ -25,13 +25,15 @@
 import java.io.IOException;
 import java.util.Collections;
 import java.util.HashMap;
-import java.util.LinkedHashSet;
+import java.util.LinkedHashMap;
 import java.util.List;
 import java.util.Map;
 import java.util.Set;
 import javax.annotation.Nullable;
 import org.apache.arrow.memory.RootAllocator;
 import org.apache.arrow.vector.FieldVector;
+import org.apache.arrow.vector.IntVector;
+import org.apache.arrow.vector.VarCharVector;
 import org.apache.arrow.vector.VectorSchemaRoot;
 import org.apache.arrow.vector.dictionary.Dictionary;
 import org.apache.arrow.vector.dictionary.DictionaryEncoder;
@@ -40,40 +42,44 @@
 import org.apache.arrow.vector.types.pojo.DictionaryEncoding;
 import org.apache.arrow.vector.types.pojo.Field;
 import org.apache.pinot.common.utils.ArrowAllocators;
+import org.apache.pinot.spi.data.readers.BatchColumnReaderFactory.ColumnBatchConsumer;
 
 
 /// Reads an Apache Arrow IPC file **one record batch at a time** through the seekable
 /// [ArrowFileReader] ([ArrowFileReader#getRecordBlocks()] +
-/// [ArrowFileReader#loadRecordBatch]), so peak resident off-heap memory is a single record
-/// batch rather than the whole materialised column set. Shared by the per-column
+/// [ArrowFileReader#loadRecordBatch]), without materializing whole columns. Shared by the per-column
 /// [BatchedArrowColumnReader]s created over it: at most one batch is loaded at any instant.
 ///
-/// Peak memory therefore equals the largest record batch, which is a write-time, producer-chosen
-/// property — the same memory model as the row-major [ArrowRecordReader]. Reading a column to
-/// completion re-loads every batch (Arrow Java loads whole batches), so the column-major consumer
-/// pays `N x` batch loads across `N` columns; this read amplification is the accepted
-/// cost of Arrow's horizontal record-batch layout. Dictionary-encoded columns are decoded per batch
-/// (mirroring the row-major [ArrowRecordExtractor]); the transient decoded vectors are released
-/// when the next batch loads.
+/// Reading one column to completion can reload every batch. Batch scans instead visit all selected columns
+/// while the batch is resident. For small UTF-8 dictionaries with Int32 keys, scans cache immutable strings
+/// across passes within a file-wide heap budget. Other dictionaries use a temporary decoded vector, or
+/// borrow the resident decoded vector if a whole-column reader has already loaded it.
 ///
 /// This class is not thread-safe.
 final class BatchedArrowFileSource implements Closeable {
+  private static final int MAX_STRING_DICTIONARY_ENTRIES = 4096;
+  private static final long STRING_DICTIONARY_BUDGET_BYTES = 4L << 20;
+  // String object, backing array header and cache slot, excluding character data.
+  private static final long ESTIMATED_STRING_ENTRY_OVERHEAD_BYTES = 64L;
 
   private final RootAllocator _allocator;
   private final FileInputStream _fileInputStream;
   private final ArrowFileReader _reader;
   private final VectorSchemaRoot _root;
   private final List<ArrowBlock> _blocks;
   private final Map<Long, Dictionary> _dictionaries;
-  private final Set<String> _availableColumns;
+  private final Map<String, FieldVector> _vectors;
   private final boolean _extractRawTimeValues;
   // Cumulative first global docId of each batch; length numBatches + 1, last entry == total docs.
   private final int[] _batchStartDoc;
-  private final int _totalDocs;
+  private int _numIndexedBatches;
 
   private int _loadedBatchIdx = -1;
+  private long _batchGeneration;
   // Decoded vectors for the currently-loaded batch, keyed by column; closed when the next batch loads.
   private final Map<String, FieldVector> _decodedCache = new HashMap<>();
+  private final Map<Long, String[]> _stringsByDictionaryId = new HashMap<>();
+  private long _remainingStringCacheBytes = STRING_DICTIONARY_BUDGET_BYTES;
 
   BatchedArrowFileSource(File dataFile, long allocatorLimit, boolean extractRawTimeValues)
       throws IOException {
@@ -87,27 +93,15 @@ final class BatchedArrowFileSource implements Closeable {
       _blocks = _reader.getRecordBlocks();
       _dictionaries = _reader.getDictionaryVectors();
 
-      Set<String> names = new LinkedHashSet<>();
-      for (FieldVector vector : _root.getFieldVectors()) {
-        names.add(vector.getField().getName());
+      // VectorSchemaRoot.getVector(String) scans the schema. Index its stable vector handles once.
+      Map<String, FieldVector> vectors = new LinkedHashMap<>();
+      for (Field field : _root.getSchema().getFields()) {
+        vectors.putIfAbsent(field.getName(), _root.getVector(field));
       }
-      _availableColumns = Collections.unmodifiableSet(names);
+      _vectors = Collections.unmodifiableMap(vectors);
 
-      // One up-front pass over the batch footers to learn each batch's row count, giving total docs
-      // and the per-batch global docId offsets. This loads one batch at a time (one-batch-resident);
-      // i
```

**File**: `pinot-plugins/pinot-input-format/pinot-arrow/src/main/java/org/apache/pinot/plugin/inputformat/arrow/DictionaryStringColumnReader.java` (added, +80/-0)
```diff
@@ -0,0 +1,80 @@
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
+package org.apache.pinot.plugin.inputformat.arrow;
+
+import javax.annotation.Nullable;
+import org.apache.arrow.vector.IntVector;
+import org.apache.arrow.vector.VarCharVector;
+
+
+/// Batch-scoped view of an Int32-keyed UTF-8 column. The file owns the dictionary and its string cache;
+/// the reader exposes logical values, never Arrow dictionary keys. Not thread-safe.
+final class DictionaryStringColumnReader extends ArrowColumnReader {
+  private final IntVector _keys;
+  private final VarCharVector _values;
+  private final String[] _strings;
+
+  DictionaryStringColumnReader(String column, IntVector keys, VarCharVector values, String[] strings) {
+    // The superclass derives the logical type from values, but docIds index keys. Read values via keyForRow().
+    super(column, values, false, keys.getValueCount());
+    _keys = keys;
+    _values = values;
+    _strings = strings;
+  }
+
+  @Override
+  public boolean isNull(int docId) {
+    int key = keyForRow(docId);
+    return key < 0 || _values.isNull(key);
+  }
+
+  @Override
+  @Nullable
+  public String getValue(int docId) {
+    return getString(docId);
+  }
+
+  @Override
+  @Nullable
+  public String getString(int docId) {
+    int key = keyForRow(docId);
+    if (key < 0) {
+      return null;
+    }
+    String value = _strings[key];
+    if (value == null) {
+      value = readUtf8(_values, key);
+      _strings[key] = value;
+    }
+    return value;
+  }
+
+  private int keyForRow(int docId) {
+    checkBounds(docId);
+    if (_keys.isNull(docId)) {
+      return -1;
+    }
+    int key = _keys.get(docId);
+    if (key < 0 || key >= _strings.length) {
+      throw new IllegalArgumentException("Invalid Arrow dictionary key " + key + " for column " + getColumnName()
+          + " with " + _strings.length + " entries");
+    }
+    return key;
+  }
+}
```

**File**: `pinot-plugins/pinot-input-format/pinot-arrow/src/test/java/org/apache/pinot/plugin/inputformat/arrow/ArrowColumnReaderTest.java` (modified, +24/-0)
```diff
@@ -18,12 +18,15 @@
  */
 package org.apache.pinot.plugin.inputformat.arrow;
 
+import java.io.IOException;
+import java.nio.charset.StandardCharsets;
 import java.sql.Timestamp;
 import java.time.LocalDateTime;
 import java.time.ZoneOffset;
 import org.apache.arrow.memory.RootAllocator;
 import org.apache.arrow.vector.BitVector;
 import org.apache.arrow.vector.TimeStampMilliVector;
+import org.apache.arrow.vector.VarCharVector;
 import org.testng.annotations.Test;
 
 import static org.testng.Assert.assertEquals;
@@ -35,6 +38,27 @@
 /// a `Boolean` for `Bool`; a `Timestamp`, or a raw epoch `Long` under `extractRawTimeValues`, for `Timestamp`.
 public class ArrowColumnReaderTest {
 
+  @Test
+  public void testUtf8ReadsReturnIndependentStrings()
+      throws IOException {
+    try (RootAllocator allocator = new RootAllocator(Long.MAX_VALUE);
+        VarCharVector strings = new VarCharVector("s", allocator)) {
+      strings.allocateNew();
+      String multibyte = "long-\u20ac-\ud83d\udc1f";
+      strings.setSafe(0, multibyte.getBytes(StandardCharsets.UTF_8));
+      strings.setSafe(1, new byte[0]);
+      strings.setNull(2);
+      strings.setSafe(3, new byte[]{(byte) 0xc3, '('});
+      strings.setValueCount(4);
+      ArrowColumnReader reader = new ArrowColumnReader("s", strings);
+      Object first = reader.getValue(0);
+      assertEquals(reader.getString(1), "");
+      assertNull(reader.getValue(2));
+      assertEquals(reader.getValue(3), "\ufffd(");
+      assertEquals(first, multibyte);
+    }
+  }
+
   @Test
   public void testBooleanReadsAsBooleanThroughGetValue()
       throws Exception {
```

**File**: `pinot-plugins/pinot-input-format/pinot-arrow/src/test/java/org/apache/pinot/plugin/inputformat/arrow/ArrowColumnarBuildIntegrationTest.java` (modified, +120/-14)
```diff
@@ -28,8 +28,11 @@
 import java.nio.charset.StandardCharsets;
 import java.nio.file.Files;
 import java.nio.file.Path;
+import java.util.ArrayList;
 import java.util.Arrays;
 import java.util.List;
+import java.util.Map;
+import java.util.Set;
 import org.apache.arrow.memory.RootAllocator;
 import org.apache.arrow.vector.BigIntVector;
 import org.apache.arrow.vector.BitVector;
@@ -41,6 +44,7 @@
 import org.apache.arrow.vector.complex.impl.UnionListWriter;
 import org.apache.arrow.vector.dictionary.Dictionary;
 import org.apache.arrow.vector.dictionary.DictionaryProvider;
+import org.apache.arrow.vector.ipc.ArrowFileReader;
 import org.apache.arrow.vector.ipc.ArrowFileWriter;
 import org.apache.arrow.vector.ipc.ArrowStreamReader;
 import org.apache.arrow.vector.ipc.ArrowStreamWriter;
@@ -52,18 +56,23 @@
 import org.apache.arrow.vector.types.pojo.Schema;
 import org.apache.pinot.segment.local.indexsegment.immutable.ImmutableSegmentLoader;
 import org.apache.pinot.segment.local.segment.creator.impl.SegmentIndexCreationDriver;
-import org.apache.pinot.segment.local.utils.CrcUtils;
+import org.apache.pinot.segment.local.segment.readers.DefaultValueColumnReader;
 import org.apache.pinot.segment.spi.ColumnMetadata;
 import org.apache.pinot.segment.spi.IndexSegment;
 import org.apache.pinot.segment.spi.SegmentMetadata;
+import org.apache.pinot.segment.spi.V1Constants;
 import org.apache.pinot.segment.spi.creator.SegmentGeneratorConfig;
+import org.apache.pinot.segment.spi.datasource.DataSource;
+import org.apache.pinot.segment.spi.store.SegmentDirectoryPaths;
 import org.apache.pinot.spi.config.table.TableConfig;
 import org.apache.pinot.spi.config.table.TableType;
 import org.apache.pinot.spi.data.DimensionFieldSpec;
 import org.apache.pinot.spi.data.FieldSpec.DataType;
+import org.apache.pinot.spi.data.readers.ColumnReader;
 import org.apache.pinot.spi.data.readers.GenericRow;
 import org.apache.pinot.spi.utils.ReadMode;
 import org.apache.pinot.spi.utils.builder.TableConfigBuilder;
+import org.roaringbitmap.buffer.MutableRoaringBitmap;
 import org.testng.annotations.AfterMethod;
 import org.testng.annotations.BeforeMethod;
 import org.testng.annotations.Test;
@@ -354,14 +363,11 @@ private File writeInt64SourceArrowFileFixture(String fileName)
   }
 
   /// Guardrail for any change that processes the Arrow source one record batch at a time: a segment
-  /// built from a multi-batch file must be byte-identical (same-path data CRC) and per-docId equal to
+  /// built from a multi-batch file must have byte-identical indexes and be per-docId equal to
   /// one built from a single-batch file carrying the same logical rows, and the naturally-ascending
   /// column must stay sorted across the batch boundary. A batch-boundary ordering bug would change
   /// `isSorted`, the inverted index on `category`, or the per-doc values. Also cross-checks
   /// the multi-batch columnar segment against the row-major segment from the same file.
-  ///
-  /// Passes on the current materialize-all build; its purpose is to fail loudly if a future
-  /// batch-bounded reader misorders docs across a boundary.
   @Test
   public void testMultiBatchColumnarEquivalence()
       throws Exception {
@@ -373,9 +379,8 @@ public void testMultiBatchColumnarEquivalence()
     File multiColSeg = buildGuardrailSegment(multiBatchFile, "guardMultiCol", true);
     File multiRowSeg = buildGuardrailSegment(multiBatchFile, "guardMultiRow", false);
 
-    // Same logical data, different batching -> byte-identical data files and per-doc values.
-    assertEquals(CrcUtils.computeDataCrc(multiColSeg), CrcUtils.computeDataCrc(singleColSeg),
-        "Multi-batch and single-batch columnar segments must have identical data CRC");
+    // Same logical data, different batching -> byte-identical indexes and per-doc values.
+    assertIndexPayloadEquivalence(singleColSeg, multiColSeg);
     assertPerDocRecordEquivalence(singleColSeg, multiColSeg, columns);
     // Cross-path: multi-batch columnar == row-major.
     assertPerDocRecordEquivalence(multiRowSeg, multiColSeg, columns);
@@ -471,7 +476,7 @@ private File writeGuardrailArrowFile(String fileName, int batchCount, int rowsPe
   @Test
   public void testRichMultiBatchEquivalence()
       throws Exception {
-    File arrowFile = writeRichMultiBatchArrowFile("rich-multi.arrow", 3, 10); // 30 docs, nulls at 0,5,10,...
+    File arrowFile = writeRichMultiBatchArrowFile("rich-multi.arrow", 7, 0, 12, 11);
     String[] columns = {"id", "color", "score", "flag", "ts"};
 
     org.apache.pinot.spi.data.Schema schema = new org.apache.pinot.spi.data.Schema();
@@ -482,23 +487,111 @@ public void testRichMultiBatchEquivalence()
     schema.addField(new DimensionFieldSpec("flag", DataType.BOOLEAN, true));
     schema.addField(new DimensionFieldSpec("ts", DataType.TIMESTAMP, true));
     TableConfig tableConfig = new TableConfigBuilder(TableType.OFFLINE).setTableName(TABLE_NAME)
-        .setNullHandlingEnabled(true).build();

```

**File**: `pinot-plugins/pinot-input-format/pinot-arrow/src/test/java/org/apache/pinot/plugin/inputformat/arrow/ArrowFileColumnReaderFactoryTest.java` (modified, +194/-0)
```diff
@@ -21,15 +21,20 @@
 import java.io.File;
 import java.io.FileOutputStream;
 import java.io.IOException;
+import java.io.UncheckedIOException;
 import java.nio.channels.FileChannel;
 import java.nio.charset.StandardCharsets;
 import java.nio.file.Files;
 import java.nio.file.Path;
 import java.sql.Timestamp;
+import java.util.ArrayList;
 import java.util.Arrays;
+import java.util.LinkedHashSet;
 import java.util.List;
 import java.util.Map;
+import java.util.Set;
 import org.apache.arrow.memory.RootAllocator;
+import org.apache.arrow.vector.BaseIntVector;
 import org.apache.arrow.vector.BigIntVector;
 import org.apache.arrow.vector.Float4Vector;
 import org.apache.arrow.vector.Float8Vector;
@@ -40,10 +45,13 @@
 import org.apache.arrow.vector.VectorSchemaRoot;
 import org.apache.arrow.vector.complex.ListVector;
 import org.apache.arrow.vector.complex.impl.UnionListWriter;
+import org.apache.arrow.vector.dictionary.Dictionary;
+import org.apache.arrow.vector.dictionary.DictionaryProvider;
 import org.apache.arrow.vector.ipc.ArrowFileWriter;
 import org.apache.arrow.vector.types.FloatingPointPrecision;
 import org.apache.arrow.vector.types.TimeUnit;
 import org.apache.arrow.vector.types.pojo.ArrowType;
+import org.apache.arrow.vector.types.pojo.DictionaryEncoding;
 import org.apache.arrow.vector.types.pojo.Field;
 import org.apache.arrow.vector.types.pojo.FieldType;
 import org.apache.arrow.vector.types.pojo.Schema;
@@ -54,14 +62,18 @@
 import org.apache.pinot.spi.utils.PinotDataType;
 import org.testng.annotations.AfterMethod;
 import org.testng.annotations.BeforeMethod;
+import org.testng.annotations.DataProvider;
 import org.testng.annotations.Test;
 
 import static org.testng.Assert.assertEquals;
 import static org.testng.Assert.assertFalse;
 import static org.testng.Assert.assertNotNull;
 import static org.testng.Assert.assertNull;
+import static org.testng.Assert.assertSame;
 import static org.testng.Assert.assertThrows;
 import static org.testng.Assert.assertTrue;
+import static org.testng.Assert.expectThrows;
+import static org.testng.Assert.fail;
 
 
 /// Unit tests for [ArrowFileColumnReaderFactory] and [ArrowColumnReader].
@@ -433,6 +445,188 @@ public void testBatchBoundedConsumptionUnderTightAllocatorLimit()
     }
   }
 
+  @Test
+  public void testFirstRandomReadPropagatesOffsetScanIOException()
+      throws IOException {
+    File file = writeMultiBatchFixture("io-error.arrow", 2, 4);
+    try (ArrowFileColumnReaderFactory factory = new ArrowFileColumnReaderFactory(file)) {
+      factory.init(oneIntColumnSchema("seqCol"));
+      ColumnReader reader = factory.getColumnReader("seqCol");
+      Files.write(file.toPath(), new byte[0]); // Footer was read at init; the payload read must now fail.
+      assertThrows(IOException.class, () -> reader.isNull(0));
+      assertThrows(IOException.class, () -> reader.getValue(0));
+      assertThrows(IOException.class, () -> reader.getInt(0));
+      assertThrows(UncheckedIOException.class, reader::getTotalDocs);
+    }
+  }
+
+  @Test
+  public void testReloadRejectsChangedBatchLengthBeforeVisitingColumns()
+      throws IOException {
+    File file = writeMultiBatchFixture("changed.arrow", 2, 4);
+    try (ArrowFileColumnReaderFactory factory = new ArrowFileColumnReaderFactory(file)) {
+      factory.init(oneIntColumnSchema("seqCol"));
+      assertEquals(factory.scanBatches(Set.of("seqCol"), (start, reader) -> assertEquals(reader.getTotalDocs(), 4)), 8);
+      // Three and four Int32 values have the same padded IPC body size. The old footer still locates both blocks.
+      writeMultiBatchFixture("changed.arrow", 2, 3);
+      IOException error = expectThrows(IOException.class, () -> factory.scanBatches(Set.of("seqCol"),
+          (start, reader) -> fail("Must not visit a batch with stale offsets")));
+      assertTrue(error.getMessage().contains("record batch 0: expected 4, got 3"), error.getMessage());
+    }
+  }
+
+  @Test
+  public void testScanBorrowsResidentDecodedVector()
+      throws IOException {
+    String value = "wide-".repeat(300);
+    Integer[] keys = new Integer[256];
+    Arrays.fill(keys, 0);
+    // Int64 keys use the vector decode fallback. One expanded vector fits; a second concurrent copy does not.
+    File file = writeStringDictionaryFixture("resident.arrow", 64, new String[]{value}, keys, 1);
+    try (ArrowFileColumnReaderFactory factory = new ArrowFileColumnReaderFactory(file)) {
+      factory.init(colorSchema(), null, Map.of(ArrowFileColumnReaderFactory.CONFIG_ALLOCATOR_LIMIT, "1048576"));
+      ColumnReader wholeColumn = factory.getColumnReader("color");
+      assertEquals(wholeColumn.getString(0), value);
+      assertEquals(factory.scanBatches(Set.of("color"),
+          (start, reader) -> assertEquals(reader.getValue(255), value)), 256);
+      assertEquals(wholeColumn.getString(255), value, "The scan must not close the borrowed vector");
+    }
+  }
+
+  @Test
+  public void testBatchScansReuseLogicalDictionaryS
```

#### Recent Merged Pull Requests:
- **PR #20584** (2026-12-16): Bump joda-time:joda-time from 2.15.1 to 2.15.2 (@dependabot[bot])
- **PR #20583** (2026-12-16): Bump com.fasterxml.jackson:jackson-bom from 2.23.0 to 2.23.1 (@dependabot[bot])
- **PR #20577** (2026-12-16): Make Pinot Unit Check optional on master (@xiangfu0)
- **PR #20571** (2026-12-15): Bump io.opentelemetry:opentelemetry-api-incubator from 1.68.0-alpha to 1.69.0-alpha (@dependabot[bot])
- **PR #20570** (2026-12-15): Bump com.google.cloud:libraries-bom from 26.95.0 to 26.96.0 (@dependabot[bot])
- **PR #20569** (2026-12-16): Bump at.yawk.lz4:lz4-java from 1.15.0 to 1.16.0 (@dependabot[bot])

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

## X. Withhold error messages from the broker response when row-level security applies

**RULE**:
When implementing operations in `pinot-broker/src/main/java/org/apache/pinot/broker/requesthandler/BaseSingleStageBrokerRequestHandler.java`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in apache/pinot. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `825456a9`: Withhold error messages from the broker response when row-level security applies. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Java data structures, boundary deserialization, API parsing, or resource lifecycles matching `pinot-broker/src/main/java/org/apache/pinot/broker/requesthandler/BaseSingleStageBrokerRequestHandler.java`.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Verified production-grade fix pattern:
  /// Handles one single-stage query. Every single-stage query runs through this method: [#handleRequest] calls it, and
  /// an `IN_SUBQUERY` subquery, which runs as a query of its own, calls it directly. The subquery runs while the outer
  /// query is compiled, before the outer query has row filters attached, so this is where its errors get redacted.
  ///
  /// When row-level security applies to the query, its error messages are withheld, see
  /// [RlsResponseUtils#redactErrorMessages]. That includes a query that fails with an exception: most failures come
  /// back as an error in the response, but some, such as a timeout, a termination or a failed scatter, leave as an
  /// exception, which the REST resource answers with its message. Such an exception is replaced by one without the
  /// details, see [RlsResponseUtils#getRedactedException]. The query still fails the same way: the REST resource
  /// answers with HTTP 500, and an `IN_SUBQUERY` subquery reports the same error code to the outer query. A
  /// [WebApplicationException] is always thrown as it is: it is an HTTP error the broker wrote on purpose, such as the
  /// 403 for a table the principal may not read, the cli
```

**NEGATIVE CONSTRAINT**:
```java
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `825456a9` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
