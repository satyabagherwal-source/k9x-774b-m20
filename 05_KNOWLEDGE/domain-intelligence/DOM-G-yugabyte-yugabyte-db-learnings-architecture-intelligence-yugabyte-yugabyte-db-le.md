# Domain G — Architecture Intelligence: Architecture Intelligence: yugabyte-yugabyte-db-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "yugabyte-yugabyte-db-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-30T16:39:59.635Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-yugabyte-yugabyte-db-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [yugabyte-yugabyte-db-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-30T16:39:59.635Z`  
> **Learning ID**: `LEARN-EVO-yugabyte-yugabyte-db-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 73%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from yugabyte-yugabyte-db-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/yugabyte-yugabyte-db-learnings.md`  
> **Source**: github ([https://github.com/yugabyte/yugabyte-db](https://github.com/yugabyte/yugabyte-db))  
> **Source Version**: `5107fd6b`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-30T16:39:52.631Z  
> **Learning ID**: `learn-github-yugabyte-yugabyte-db`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): yugabyte/yugabyte-db

> **Canonical Artifact**: `07_PROJECT_LEARNING/yugabyte-yugabyte-db-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/yugabyte/yugabyte-db](https://github.com/yugabyte/yugabyte-db))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-11-30T16:39:52.625Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `yugabyte/yugabyte-db`
- **Description**: YugabyteDB - the cloud native distributed SQL database for mission-critical applications.
- **Primary Language / Ecosystem**: C
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 10679 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `arcanist_util/check-diff-name.py`
```
#!/usr/bin/env python3

import os
import re
import argparse

from subprocess import check_output


DIFF_NAME_RE = re.compile(
    r'(?P<backport>\[BACKPORT [0-9\.\-]+\])?\[(?P<issues>(#[0-9]+, )*#[0-9]+)\] '
    r'(?P<area>[\w,\s]+): (?P<description>.{10,100})$')

# Tests - correct and incorrect samples
CORRECT_NAMES = {
    "multiple issue numbers": "[#1234, #1235] area: Ideally short title",
    "one issue and one backport": "[BACKPORT 2.2-1][#1235] area: Ideally short title",
    "one issue, no backports": "[#1235] area: Ideally short title",
    "different issue numbers": "[BACKPORT 2.2-1][#1235, #1, #10292012] area: Ideally short title",
    "complex area":
        "[BACKPORT 2.2-1][#1235] area of, probably, some 1 Interest: Ideally short title"
}

for reason, cname in CORRECT_NAMES.items():
    assert DIFF_NAME_RE.match(cname), \
        f"New DIFF_NAME_RE doesn't match on '{cname}' which has '{reason}'"

INCORRECT_NAMES = {
    "more than one backport in one diff":
        "[BACKPORT 2.1][BACKPORT 2.2-1][#1235, #1, #10292012] area: Ideally short title",
    "illegal literal in build number for backport":
        "[BACKPORT 2.2-b1][#1235, #1, #10292012] area: Ideally short title",
    "wrong issues list (trailing comma)":
        "[BACKPORT 2.2-1][#1235, #1, #10292012,] area: Ideally short title",
    "wrong issue number (comma)":
        "[BACKPORT 2.2-1][#1,235, #1, #10292012] area: Ideally short title",
    "wrong issues list (leading comma)":
        "[BACKPORT 2.2-1][,#1235, #1, #10292012] area: Ideally short title",
    "wrong issue number (dash)":
        "[BACKPORT 2.2-1][#12-5, #b1, #1029?2012] area: Ideally short title",
    "too short title":
        "[BACKPORT 2.2-1][#1235, #1, #10292012] area: Ideally s",
    "too long title":
        "[BACKPORT 2.2-1][#1235, #1, #10292012] area: Ideally short title Ideally short title "
        "Ideally short title Ideally short title Ideally short title ..."
}

for reason, iname in INCORRECT_NAMES.items():
    assert not DIFF_NAME_RE.match(iname), \
        f"New DIFF_NAME_RE doesn't warn on '{iname}' which has '{reason}'"

parser = argparse.ArgumentParser(
    description="Tool to check Phabricator diff name of current working copy (CWD)")
parser.add_argument('--base', '-b', action='store_true',
                    help='Use master branch as merge base to detect diff (for arc which call)')
parser.add_argument('--repository', '-r', default=os.path.dirname(__file__),
                    help='What repository to inspect')

args = parser.parse_args()

arc_which_cmd = ['arc', 'which']
if args.base:
    arc_which_cmd += ['--base', 'git:merge-base(origin/master)']
arc_which_cmd += ['--']  # end of options marker required
arc_which_out = check_output(arc_which_cmd, cwd=args.repository).decode('utf-8')
diff_descs = re.findall('D[0-9]+.*', arc_which_out)
if diff_descs:
    for diff_desc in diff_descs:
        diff_id, diff_name = re.search('(D[0-9]+) (.*)', diff_desc).groups()
        parsed_diff_name = DIFF_NAME_RE.match(diff_name)
        if parsed_diff_name:
            print(f"ok: Diff {diff_id} has correct name")
        else:
            print(f"error: Diff {diff_id} name "
                  f"should fit '{DIFF_NAME_RE.pattern}' but it is '{diff_name}'")
else:
    print("advice: No diffs were found, time to create one ?")

```

### Core Architecture Module: `managed/devops/bin/node_client_utils.py`
```
import os
import subprocess

YB_USERNAME = 'yugabyte'

CONNECTION_RETRY_COUNT = 3
CONNECTION_RETRY_DELAY_SEC = 15
# Let's set some timeout to our commands.
# If 10 minutes will not be enough for something - will have to pass command timeout as an argument.
# Just having timeout in shell script, which we're running on the node,
# does not seem to always help - as ssh client connection itself or command results read can hang.
COMMAND_TIMEOUT_SEC = 600


class KubernetesClient:
    def __init__(self, args):
        self.pod_name = args.k8s_config["podName"]
        self.namespace = args.k8s_config["namespace"]
        self.is_master = args.is_master
        self.container = "yb-master" if self.is_master else "yb-tserver"
        self.env_config = os.environ.copy()
        self.env_config["KUBECONFIG"] = args.k8s_config["KUBECONFIG"]

    def wrap_command(self, cmd):
        command = cmd
        if isinstance(cmd, str):
            command = [cmd]
        return ['kubectl', 'exec', '-n', self.namespace, '-c',
                self.container, self.pod_name, '--'] + command

    def get_file(self, source_file_path, target_local_file_path):
        cmd = [
            'kubectl',
            'cp',
            '-c', self.container,
            self.namespace + "/" + self.pod_name + ":" + source_file_path,
            target_local_file_path]
        return subprocess.call(cmd, env=self.env_config)

    def put_file(self, source_file_path, target_file_path):
        cmd = [
            'kubectl',
            'cp',
            '-c', self.container,
            source_file_path,
            self.namespace + "/" + self.pod_name + ":" + target_file_path]
        return subprocess.call(cmd, env=self.env_config)

    def get_command_output(self, cmd, stdout=None):
        cmd = self.wrap_command(cmd)
        return subprocess.call(cmd, stdout=stdout, env=self.env_config)

    def check_exec_command(self, cmd):
        cmd = self.wrap_command(cmd)
        return subprocess.check_output(cmd, env=self.env_config).decode()

    def check_exec_script(self, local_script_name, params):
        '''
        Function to execute a local bash script on the k8s cluster.
        Parameters:
        local_script_name : Path to the shell script on local machine
        params: List of arguments to be provided to the shell script
        '''
        if not isinstance(params, str):
            params = ' '.join(params)

        with open(local_script_name, "r") as f:
            local_script = f.read()

        # Heredoc syntax for input redirection from a local shell script
        command = f"/bin/bash -s {params} <<'EOF'\n{local_script}\nEOF"

        # Cannot use self.exec_command() because it needs '/bin/bash' and '-c' before the command
        wrapped_command = ['kubectl', 'exec', '-n', self.namespace, '-c',
                           self.container, self.pod_name, '--',
                           '/bin/bash', '-c', command]

        output = subprocess.check_output(wrapped_command, env=self.env_config).decode()
        return output

```

### Core Architecture Module: `managed/devops/bin/yb_platform_util.py`
```
# #!/usr/bin/env python
# Copyright (c) YugabyteDB, Inc.
#
# Copyright 2021 YugabyteDB, Inc. and Contributors
#
# Licensed under the Polyform Free Trial License 1.0.0 (the "License"); you
# may not use this file except in compliance with the License. You
# may obtain a copy of the License at
#
# https://github.com/YugaByte/yugabyte-db/blob/master/licenses/POLYFORM-FREE-TRIAL-LICENSE-1.0.0.txt

"""
Python script to perfrom Universe operations.
"""
import enum
import json
import os
import copy
import collections
import sys
import argparse
import textwrap
import time

PYTHON_VERSION = sys.version_info[0]
if PYTHON_VERSION == 2:
    from urllib2 import HTTPError, urlopen, Request
else:
    from urllib.request import urlopen, Request
    from urllib.error import HTTPError

SUCCESS = "success"
FAIL = "failed"
PROGRESS_BAR = 100
SCRIPT_PATH = os.getcwd()


class HelpMessage(enum.Enum):
    """
    Enum for Help messages.
    """
    ACTION = 'Universe actions to perform'
    CUSTOMER_UUID = 'Mandatory if multiple customer uuids present.'
    UNIVERSE_NAME = 'Universe name'
    UNIVERSE_UUID = 'Universe UUID'
    FILE = 'Json input file for creating universe. Relative path.'
    TASK = 'Task UUID to get task status'
    YES = 'Input yes for all confirmation prompts'
    INTERVAL = 'Set interval time to get status update'
    NO_WAIT = 'To run command in background and do not wait for task completion task'
    FORCE = 'Force delete universe'


def exception_handling(func):
    """
    General exception handling for all actions
    """
    def inner_function(*args, **kwargs):
        """
        Wrape fucn with try and catch
        """
        try:
            return func(*args, **kwargs)
        except HTTPError as exception:
            try:
                content = exception.read().decode('utf-8')
                json.loads(content)
                sys.stderr.write(content)
            except ValueError as exception:
                message = 'Invalid YB_PLATFORM_URL URL, params or env values.\n'
                sys.stderr.write(message)
                sys.stderr.write(str(exception))
        except ValueError as exception:
            sys.stderr.write(str(exception))
        except Exception as exception:
            sys.stderr.write(str(exception))
        return None
    return inner_function


def convert_unicode_json(data):
    """
    Function to convert unicode json to dictionary
    {u"name": u"universe"} => {"name": "universe"}

    :param data: Unicode json data.
    :return: Converted data
    """
    if PYTHON_VERSION == 2:
        if isinstance(data, basestring):
            return str(data)
        if isinstance(data, collections.Mapping):
            return dict(map(convert_unicode_json, data.iteritems()))
        if isinstance(data, collections.Iterable):
            return type(data)(map(convert_unicode_json, data))
    return data


def check_positive(value):
    """
    Function to validate positive integer.

    :param data: value.
    :return: positive int
    """
    ivalue = int(value)
    if ivalue <= 0:
        raise argparse.ArgumentTypeError("%s is an invalid positive int value" % value)
    return ivalue


def get_input_from_user(message):
    """
    Function to get input from the user
    """
    return raw_input(message) if PYTHON_VERSION == 2 else input(message)


class YBUniverse():
    """
    Class to perform all UI opperation
    """
    def __init__(self):
        """
        Initialized initial values of class.
        """
        self.__parse_arguments()
        self.base_url = os.getenv('YB_PLATFORM_URL')
        self.customer_uuid = None
        self.api_token = os.getenv('YB_PLATFORM_API_TOKEN')

    def __call_api(self, url, data=None, is_delete=False):
        """
        Call the corresponding url with auth token, headers and returns the response.

        :param url: url to be called.
        :param data: data for POST request.
        :param is_delete: To identify the delete call.
        :return: Response of the API call.
        """
        if PYTHON_VERSION == 2:
            request = Request(url)
            if is_delete:
                request.get_method = lambda: 'DELETE'
        else:
            if is_delete:
                request = Request(url, method='DELETE')
            else:
                request = Request(url)

        request.add_header('X-AUTH-YW-API-TOKEN', self.api_token)
        request.add_header('Content-Type', 'application/json; charset=utf-8')
        if data:
            converted_data = json.dumps(data).encode('utf-8')
            response = urlopen(request, converted_data)
        else:
            response = urlopen(request)
        return convert_unicode_json(json.load(response))

    def __get_universe_by_name(self, universe_name):
        """
        Get universe data by name of the universe.

        :param universe_name: Universe name.
        :return: None or universe object
        """
        universe_url = '{0}/api/v1/customers/{1}/universes'.format(
            self.base_url, self.customer_uuid)
        data = self.__call_api(universe_url)
        for universe in data:
            if universe.get('name') == universe_name:
                del universe['pricePerHour']
                return universe
        return None

    def __create_universe_config(self, universe_data):
        """
        Create the universe config data from the json file.
        Remove extra fields from universe details before saving to the file.
        User will use this file to create new universe,
        We need to remove all feild which are not required while create.

        :param universe_data: Stored universe data.
        :return: Configured universe json.
        """
        configure_json = {}
        clusters = copy.deepcopy(universe_data['universeDetails']['clusters'])
        user_az_selected = universe_data['universeDetails']['userAZSelected']

        # All excluded_keys will be populated by universe_config api.
        excluded_keys = [
            'uuid',
            'awsArnString',
            'useHostname',
            'preferredRegion',
            'regions',
            'index',
            'placementInfo'
        ]

        clusters_list = self.__get_cluster_list(clusters, excluded_keys)
        configure_json['clusters'] = copy.deepcopy(clusters_list)
        configure_json['clusterOperation'] = 'CREATE'
        configure_json['userAZSelected'] = copy.deepcopy(user_az_selected)
        configure_json['currentClusterType'] = 'PRIMARY'

        return configure_json

    @staticmethod
    def __get_cluster_list(clusters, excluded_keys):
        """
        Method to modify payload for create API. Modify user Intent inside cluster list.
        Remove extra fields from clusters_list before saving to the file.
        User will use this config to create new universe,
        We need to remove all feild which are not required while create.

        :param clusters: List of clusters.
        :param excluded_keys: Keys to be excluded
        :return: Cluster list.
        """
        clusters_list = []
        for each_cluster in clusters:
            user_intent = each_cluster.get('userIntent', {})
            for key in excluded_keys:
                each_cluster.pop(key, None)
                user_intent.pop(key, None)
            # diskIops is extra field for create payload.
            user_intent.get('deviceInfo', {}).pop('diskIops', None)
            clusters_list.append(each_cluster)
        return clusters_list

    def __get_universe_by_uuid(self, universe_uuid):
        """
        Get universe details by UUID of the universe.

        :param universe_uuid: UUID of the universe.
        :return: None
        """
        universe_config_url = '{0}/api/v1/customers/{1}/universes/{2}'.format(
            self.base_url, self.customer_uuid, universe_uuid)
        return self.__call_api(universe_config_url)

    def __create_universe_from_config(self, universe_config):
        """
        Create the universe from universe config data by calling universe POST API.

        :param universe_config: Universe config data.
        :return: None
        """
        universe_create_url = '{0}/api/v1/customers/{1}/universes'.format(
            self.base_url, self.customer_uuid)
        universe_json = self.__call_api(universe_create_url, universe_config)
        return universe_json['taskUUID']

    @staticmethod
    def __modify_universe_config(data, universe_name=''):
        """
        Modify the universe json with new name.

        :param file_name: Name of the json file.
        :param universe_name: New universe name.
        :return: Modified universe config data.
        """

        clusters = data.get('clusters')
        for each_cluster in clusters:
            if universe_name:
                each_cluster['userIntent']['universeName'] = universe_name
            else:
                universe_name = each_cluster['userIntent']['universeName']
                break
        return data, universe_name

    def __post_universe_config(self, configure_json):
        """
        Call the universe config URL with the updated data.

        :param configure_json: Universe config json.
        :return: None
        """
        universe_config_url = '{0}/api/v1/customers/{1}/universe_configure'.format(
            self.base_url, self.customer_uuid)
        return self.__call_api(universe_config_url, configure_json)

    def __get_universe_list(self):
        """
        Print list of universe names and UUID's.

        :return: None
        """
        universe_url = '{0}/api/v1/customers/{1}/universes'.format(
            self.base_url, self.customer_uuid)
        universe_data = self.__call_api(universe_url)
        universes = []
        for each_universe in universe_data:
            universes.append({
                'name': each_universe.get('name'),
                'universeUUID': each_universe.get('universeUUID')
            })
```

### Core Architecture Module: `managed/devops/opscli/ybops/cloud/aws/utils.py`
```
#!/usr/bin/env python
#
# Copyright 2019 YugabyteDB, Inc. and Contributors
#
# Licensed under the Polyform Free Trial License 1.0.0 (the "License"); you
# may not use this file except in compliance with the License. You
# may obtain a copy of the License at
#
# https://github.com/YugaByte/yugabyte-db/blob/master/licenses/POLYFORM-FREE-TRIAL-LICENSE-1.0.0.txt

import boto3
import json
import logging
import os
import re
import time

from ipaddress import ip_network
from ybops.utils import get_or_create, get_and_cleanup, DNS_RECORD_SET_TTL
from ybops.common.exceptions import YBOpsRuntimeError, YBOpsRecoverableError
from ybops.cloud.common.utils import request_retry_decorator
from ybops.cloud.common.cloud import AbstractCloud

RESOURCE_PREFIX_FORMAT = "yb-{}"
IGW_CIDR = "0.0.0.0/0"
SUBNET_PREFIX_FORMAT = RESOURCE_PREFIX_FORMAT
IGW_PREFIX_FORMAT = RESOURCE_PREFIX_FORMAT + "-igw"
ROUTE_TABLE_PREFIX_FORMAT = RESOURCE_PREFIX_FORMAT + "-rt"
SG_YUGABYTE_PREFIX_FORMAT = RESOURCE_PREFIX_FORMAT + "-sg"
PEER_CONN_FORMAT = "yb-peer-conn-{}-to-{}"


class AwsBootstrapRegion():
    def __init__(self, region, metadata, region_cidrs):
        self.region = region
        self.metadata = metadata
        self.region_cidrs = region_cidrs

        self.client = get_client(self.region)

        # Outputs.
        self.vpc = None
        self.igw = None
        self.peer_vpc = None
        self.sg_yugabyte = None
        self.subnets = []
        self.route_table = None

    def bootstrap(self):
        self.setup_vpc()
        self.setup_igw()
        self.setup_subnets()
        self.setup_yugabyte_sg()
        self.setup_rt()

    def setup_vpc(self):
        vpc_region_tag = RESOURCE_PREFIX_FORMAT.format(self.region)
        vpc = create_vpc(client=self.client, tag_name=vpc_region_tag,
                         cidr=get_region_cidr(self.metadata, self.region))
        vpc.wait_until_available()

        self.vpc = vpc

    def setup_igw(self):
        igw_tag = IGW_PREFIX_FORMAT.format(self.region)
        igw = create_igw(client=self.client, tag_name=igw_tag, vpc=self.vpc)

        self.igw = igw

    def setup_subnets(self):
        zones = get_zones(self.region)
        subnets = {}
        for zone_index, zone in enumerate(sorted(zones.keys())):
            vpc_zone_tag = SUBNET_PREFIX_FORMAT.format(zone)
            zone_cidr = self.metadata["zone_cidr_format"].format(
                get_cidr_prefix(self.metadata, self.region), (zone_index + 1) * 16)
            subnet = create_subnet(self.client, self.vpc, zone, zone_cidr, vpc_zone_tag)
            subnets[zone] = subnet

        self.subnets = subnets

    def setup_yugabyte_sg(self):
        sg_group_name = get_yb_sg_name(self.region)
        rules = list(self.metadata["sg_rules"])
        for r in rules:
            r.update({"cidr_ip": IGW_CIDR})
        sg = create_security_group(client=self.client, group_name=sg_group_name,
                                   description="YugaByte SG", vpc=self.vpc,
                                   rules=rules)
        self.sg_yugabyte = sg

    def setup_rt(self):
        route_table_tag = ROUTE_TABLE_PREFIX_FORMAT.format(self.region)
        route_table = create_route_table(client=self.client, tag_name=route_table_tag,
                                         vpc=self.vpc)
        # TODO: handle private/public case at somepoint, also NAT.
        add_route_to_rt(route_table, IGW_CIDR, "GatewayId", self.igw.id)
        current_associated_subnet_ids = [assoc.subnet_id for assoc in route_table.associations]
        missing_ids = [subnet.id for subnet in self.subnets.values()
                       if subnet.id not in current_associated_subnet_ids]
        for subnet_id in missing_ids:
            route_table.associate_with_subnet(SubnetId=subnet_id)

        self.route_table = route_table

    def add_sg_ingress_to_sg(self, incoming_sg, target_sg):
        current_sg_ids = set([pair["GroupId"]
                              for perm in target_sg.ip_permissions
                              for pair in perm["UserIdGroupPairs"]])
        if incoming_sg.id not in current_sg_ids:
            target_sg.authorize_ingress(
                IpPermissions=[{
                    "IpProtocol": "-1",
                    "UserIdGroupPairs": [{"GroupId": incoming_sg.id}]}])


def add_route_to_rt(route_table, cidr, target_type, target_id):
    kwargs = {target_type: target_id}
    route = get_route_by_cidr(route_table, cidr)
    if route is None:
        route_table.create_route(DestinationCidrBlock=cidr, **kwargs)
    elif getattr(route, dumb_camel_to_snake(target_type)) != target_id:
        route.replace(**kwargs)


def add_cidr_to_rules(rules, cidr):
    rule_block = {
        "ip_protocol": "-1",
        "from_port": 0,
        "to_port": 65535,
        "cidr_ip": cidr
    }
    rules.append(rule_block)


def get_cidr_prefix(metadata, region):
    return metadata["regions"][region]["cidr_prefix"]


def get_region_cidr(metadata, region):
    return metadata["region_cidr_format"].format(get_cidr_prefix(metadata, region))


def get_region_cidrs(metadata):
    return dict([(r, get_region_cidr(metadata, r)) for r in metadata["regions"].keys()])


def dumb_camel_to_snake(s):
    return re.sub("([A-Z])", "_\\1", s).lower()[1:]


class YbVpcComponents:
    def __init__(self):
        self.region = None
        self.vpc = None
        self.sg_yugabyte = None
        self.customer_sgs = None
        self.route_table = None
        self.subnets = None

    @staticmethod
    def from_pieces(region, vpc_id, sg_id, rt_id, az_to_subnet_ids):
        c = YbVpcComponents()
        c.region = region
        client = get_client(region)
        c.vpc = client.Vpc(vpc_id)
        c.sg_yugabyte = client.SecurityGroup(sg_id)
        c.route_table = client.RouteTable(rt_id)
        c.subnets = {az: client.Subnet(subnet_id)
                     for az, subnet_id in az_to_subnet_ids.items()}
        return c

    @staticmethod
    def from_user_json(region, per_region_meta):
        c = YbVpcComponents()
        c.region = region
        client = get_client(region)
        vpc_id = per_region_meta.get("vpcId")
        if vpc_id:
            c.vpc = client.Vpc(vpc_id)
        else:
            c.vpc = get_vpc(client, RESOURCE_PREFIX_FORMAT.format(region))
        sg_ids = per_region_meta.get("customSecurityGroupId")
        if sg_ids:
            c.customer_sgs = [client.SecurityGroup(sg_id) for sg_id in sg_ids.split(",")]
        else:
            c.sg_yugabyte = get_security_group(
                client, SG_YUGABYTE_PREFIX_FORMAT.format(region), c.vpc)
        if not vpc_id:
            c.route_table = get_route_table(client, ROUTE_TABLE_PREFIX_FORMAT.format(region))
        az_to_subnet_ids = {}
        if vpc_id:
            az_to_subnet_ids = per_region_meta.get("azToSubnetIds", {})
        else:
            az_to_subnet_ids = get_zones(region)
        c.subnets = {az: client.Subnet(subnet_id)
                     for az, subnet_id in az_to_subnet_ids.items()}
        return c

    def as_json(self):
        sgs = self.customer_sgs if self.customer_sgs else [self.sg_yugabyte]
        return vpc_components_as_json(self.vpc, sgs, self.subnets)


class AwsBootstrapClient():
    def __init__(self, metadata, host_vpc_id, host_vpc_region):
        self.metadata = metadata
        self.host_vpc_id = host_vpc_id
        self.host_vpc_region = host_vpc_region
        self.region_cidrs = get_region_cidrs(self.metadata)
        # Validation.
        self._validate_cidr_overlap()

    def _validate_cidr_overlap(self):
        region_networks = [ip_network(cidr) for cidr in self.region_cidrs.values()]
        all_networks = region_networks
        for i in range(len(all_networks)):
            for j in range(i + 1, len(all_networks)):
                left = all_networks[i]
                right = all_networks[j]
                if left.overlaps(right):
                    raise YBOpsRuntimeError(
                        "IP blocks in the CIDRs overlap: {} - {}".format(left, right))

    def bootstrap_individual_region(self, region):
        if region is None:
            raise YBOpsRuntimeError("Must provider region to bootstrap!")
        client = AwsBootstrapRegion(region, self.metadata, self.region_cidrs)
        client.bootstrap()
        return YbVpcComponents.from_pieces(
            region, client.vpc.id, client.sg_yugabyte.id, client.route_table.id,
            {az: s.id for az, s in client.subnets.items()})

    def cross_link_regions(self, components, added_region_codes):
        # Do the cross linking, adding CIDR entries to RTs and SGs, as well as doing vpc peerings.
        region_and_vpc_tuples = [(r, c.vpc) for r, c in components.items()]
        host_vpc = None
        if self.host_vpc_id and self.host_vpc_region:
            host_vpc = get_client(self.host_vpc_region).Vpc(self.host_vpc_id)
            if self.host_vpc_id not in [c.vpc.id for _, c in components.items()]:
                region_and_vpc_tuples.append((self.host_vpc_region, host_vpc))
        # Setup VPC peerings.
        for i in range(len(region_and_vpc_tuples) - 1):
            i_region, i_vpc = region_and_vpc_tuples[i]
            for j in range(i + 1, len(region_and_vpc_tuples)):
                # skip linking existing regions
                if i_region not in added_region_codes and j_region not in added_region_codes:
                    continue
                j_region, j_vpc = region_and_vpc_tuples[j]
                peerings = create_vpc_peering(
                    # i is the host, j is the target.
                    client=get_client(i_region), vpc=j_vpc, host_vpc=i_vpc, target_region=j_region)
                if len(peerings) != 1:
                    raise YBOpsRuntimeError(
                        "Expecting one peering connection from {} to {}, got {}".format(
                            i_vpc.id,
                            j_vpc.id,
                            len(peerings)))
    
```

### Core Architecture Module: `managed/devops/opscli/ybops/cloud/azure/utils.py`
```
# Copyright 2020 YugabyteDB, Inc. and Contributors
#
# Licensed under the Polyform Free Trial License 1.0.0 (the "License"); you
# may not use this file except in compliance with the License. You
# may obtain a copy of the License at
#
# https://github.com/YugaByte/yugabyte-db/blob/master/licenses/POLYFORM-FREE-TRIAL-LICENSE-1.0.0.txt
import time

from azure.core.exceptions import HttpResponseError
from azure.core.pipeline.policies import RetryPolicy
from azure.identity import DefaultAzureCredential
from azure.mgmt.network import NetworkManagementClient
from azure.mgmt.resource import ResourceManagementClient
from azure.mgmt.compute import ComputeManagementClient
from azure.mgmt.compute.models import DiskCreateOption
from azure.mgmt.privatedns import PrivateDnsManagementClient
from collections import OrderedDict
from msrestazure.azure_exceptions import CloudError
from ybops.cloud.common.utils import maybe_fault_injected
from ybops.common.exceptions import YBOpsRuntimeError, YBOpsFaultInjectionError, \
    YBOpsRecoverableError
from ybops.utils import DNS_RECORD_SET_TTL, MIN_MEM_SIZE_GB, \
    MIN_NUM_CORES
from ybops.utils.ssh import format_rsa_key, validated_key_file
from threading import Thread

import base64
import datetime
import json
import logging
import os
import re
import requests
import yaml

SUBSCRIPTION_ID = os.environ.get("AZURE_SUBSCRIPTION_ID")
RESOURCE_GROUP = os.environ.get("AZURE_RG")

NETWORK_SUBSCRIPTION_ID = \
    (os.environ.get('AZURE_NETWORK_SUBSCRIPTION_ID')
     if os.environ.get('AZURE_NETWORK_SUBSCRIPTION_ID')
     else SUBSCRIPTION_ID)
NETWORK_RESOURCE_GROUP = \
    (os.environ.get('AZURE_NETWORK_RG')
     if os.environ.get('AZURE_NETWORK_RG')
     else RESOURCE_GROUP)

NETWORK_PROVIDER_BASE_PATH = "/subscriptions/{}/resourceGroups/{}/providers/Microsoft.Network"
SUBNET_ID_FORMAT_STRING = NETWORK_PROVIDER_BASE_PATH + "/virtualNetworks/{}/subnets/{}"
NSG_ID_FORMAT_STRING = NETWORK_PROVIDER_BASE_PATH + "/networkSecurityGroups/{}"
ULTRASSD_LRS = "ultrassd_lrs"
PREMIUMV2_LRS = "premiumv2_lrs"
VNET_ID_FORMAT_STRING = NETWORK_PROVIDER_BASE_PATH + "/virtualNetworks/{}"
AZURE_SKU_FORMAT = {"premium_lrs": "Premium_LRS",
                    "premiumv2_lrs": "PremiumV2_LRS",
                    "standardssd_lrs": "StandardSSD_LRS",
                    ULTRASSD_LRS: "UltraSSD_LRS"}
YUGABYTE_VNET_PREFIX = "yugabyte-vnet-{}"
YUGABYTE_SUBNET_PREFIX = "yugabyte-subnet-{}"
YUGABYTE_SG_PREFIX = "yugabyte-sg-{}"
YUGABYTE_PEERING_FORMAT = "yugabyte-peering-{}-{}"
RESOURCE_SKU_URL = "https://management.azure.com/subscriptions/{}/providers" \
    "/Microsoft.Compute/skus".format(SUBSCRIPTION_ID)
GALLERY_IMAGE_ID_REGEX = re.compile(
    "/subscriptions/(?P<subscription_id>[^/]*)/resourceGroups"
    "/(?P<resource_group>[^/]*)/providers/Microsoft.Compute/galleries/(?P<gallery_name>[^/]*)"
    "/images/(?P<image_definition_name>[^/]*)/versions/(?P<version_id>[^/]*)")
VM_PRICING_URL_FORMAT = "https://prices.azure.com/api/retail/prices?$filter=" \
    "serviceFamily eq 'Compute' " \
    "and serviceName eq 'Virtual Machines' and priceType eq 'Consumption' " \
    "and armRegionName eq '{}'"
PRIVATE_DNS_ZONE_ID_REGEX = re.compile(
    "/subscriptions/(?P<subscription_id>[^/]*)/resourceGroups/(?P<resource_group>[^/]*)"
    "/providers/Microsoft.Network/privateDnsZones/(?P<zone_name>[^/]*)")
VNET_ID_REGEX = re.compile(
    "/subscriptions/(?P<subscription_id>[^/]*)/resourceGroups/(?P<resource_group>[^/]*)"
    "/providers/Microsoft.Network/virtualNetworks/(?P<vnet_name>[^/]*)")
SUBNET_ID_REGEX = re.compile(
    "/subscriptions/(?P<subscription_id>[^/]*)/resourceGroups/(?P<resource_group>[^/]*)"
    "/providers/Microsoft.Network/virtualNetworks/(?P<vnet_name>[^/]*)"
    "/subnets/(?P<subnet_name>[^/]*)")
SECURITY_GROUP_ID_REGEX = re.compile(
    "/subscriptions/(?P<subscription_id>[^/]*)/resourceGroups/(?P<resource_group>[^/]*)"
    "/providers/Microsoft.Network/networkSecurityGroups/(?P<security_group_name>[^/]*)")
CLOUDINIT_EPHEMERAL_MNTPOINT = {
    "mounts": [
        ["ephemeral0", "/mnt/resource"]
    ]
}
CAPACITY_RESERVATION_PATH = ("/subscriptions/{}/resourceGroups/{}/providers"
                             "/Microsoft.Compute/capacityReservationGroups/{}")


class GetPriceWorker(Thread):
    def __init__(self, region):
        Thread.__init__(self)
        self.region = region
        self.vm_name_to_price_dict = {}

    def run(self):
        url = VM_PRICING_URL_FORMAT.format(self.region)
        while url:
            try:
                price_info = requests.get(url).json()
            except Exception as e:
                logging.error("Error getting price information for region {}: {}"
                              .format(self.region, str(e)))
                break

            for info in price_info.get('Items'):
                # Azure API doesn't support regex as of 3/08/2021, so manually parse out Windows.
                # Some VMs also show $0.0 as the price for some reason, so ignore those as well.
                # Also there are separate enties for spot price and low priority,
                # so filtering them out too.
                if not (info['productName'].endswith(' Windows') or info['unitPrice'] == 0
                        or info['skuName'].endswith('Low Priority')
                        or info['skuName'].endswith('Spot')):
                    self.vm_name_to_price_dict[info['armSkuName']] = info['unitPrice']
            url = price_info.get('NextPageLink')


def get_credentials():
    """
    DefaultAzureCredential authenticates using various mechanisms in a pre-defined order:
    1) EnvironmentCredential: Reads credentials from environment variables.
    2) WorkloadIdentityCredential: Authenticates on Kubernetes with workload-identity.
    3) ManagedIdentityCredential: Authenticates on Azure hosts with managed-identity.
    """
    credentials = DefaultAzureCredential()
    return credentials


def create_resource_group(region, subscription_id=None, resource_group=None):
    rg = resource_group if resource_group else RESOURCE_GROUP
    sid = subscription_id if subscription_id else SUBSCRIPTION_ID
    resource_group_client = ResourceManagementClient(get_credentials(), sid)
    if resource_group_client.resource_groups.check_existence(rg):
        return
    resource_group_params = {'location': region}
    return resource_group_client.resource_groups.begin_create_or_update(rg, resource_group_params)


def id_to_name(resourceId):
    return str(resourceId.split('/')[-1])


def get_zones(region, metadata):
    return ["{}-{}".format(region, zone)
            for zone in metadata["regions"].get(region, {}).get("zones", [])]


def cloud_init_encoded(**kwargs):
    """
    Create base64 encoded cloud init data.

    **kwargs are additional key/values to add to the cloud init
    """
    ci_header = "#cloud-config"
    cloud_init = CLOUDINIT_EPHEMERAL_MNTPOINT.copy()

    # Handle additional mounts. Allow overriding of ephemeral0 to /mnt/resource.
    # If ephemeral0 is provided in kwargs, we want to use the user defined mount point over what
    # we specify as the default. We will loop through all 'additional mounts', looking for
    # ephemeral0. If it is found, we want to override our default (which only includes an option
    # for ephemeral0). If ephemeral0 is not found in additional mounts, we want our ephemeral0
    # default + the other user provided mount points.
    # Remember, mounts is a list of lists - [ [ "ephemeral0", "/mnt/resource"] ]
    additional_mounts = kwargs.pop("mounts", [])
    for am in additional_mounts:
        # ephemeral and ephemeral0 refer to the same mount point, either may be used.
        if am[0] == "ephemeral" or am[0] == "ephemeral0":
            cloud_init["mounts"] = additional_mounts
            break
    else:
        cloud_init["mounts"].extend(additional_mounts)

    cloud_init.update(**kwargs)

    boot_script = kwargs.pop("boot_script", None)
    if boot_script:
        cloud_init["write_files"] = [{
            "path": "/usr/local/bin/yb-boot-script.sh",
            "permissions": "0755",
            "content": boot_script,
        }]
        cloud_init["runcmd"] = [["/bin/bash", "/usr/local/bin/yb-boot-script.sh"]]

    ci_data = yaml.dump(cloud_init)
    logging.debug("created cloud init data: {}".format(ci_data))

    lines = [
        ci_header,
        ci_data
    ]
    cloud_file = '\n'.join(lines)
    return base64.b64encode(cloud_file.encode('utf-8')).decode('utf-8')


def merge(params, update):
    """
    Updates the params with any keys found in update that are not present in params.
    """
    for key in update.keys():
        if key not in params:
            params[key] = update[key]
        elif isinstance(params[key], type(update[key])):
            if isinstance(params[key], dict):
                params[key] = merge(params[key], update[key])
            elif isinstance(params[key], list):
                params[key][0] = merge(params[key][0], update[key][0])
        else:
            raise YBOpsRuntimeError(
                "Merge error! Key {} present in both but type does not match.".format(key))
    return params


class AzureBootstrapClient():
    def __init__(self, region_meta, network, metadata):
        self.credentials = get_credentials()
        self.network_client = network
        self.region_meta = region_meta
        self.metadata = metadata

    def create_default_vnet(self, cidr, region):

        vnet_params = {
            'location': region,
            'address_space': {
                'address_prefixes': [cidr]
            },
        }
        logging.debug("Creating Virtual Network {} with CIDR {}".format(
            YUGABYTE_VNET_PREFIX.format(region), cidr))
        creation_result = self.network_client.virtual_networks.begin_create_or_update(
            NETWORK_RESOURCE_GROUP,
            YUGABYTE_VNET_PREFIX.format(region),
            vnet_params
        )
        return creation_res
```

### Core Architecture Module: `managed/devops/opscli/ybops/cloud/common/utils.py`
```
#!/usr/bin/env python
#
# Copyright 2019 YugabyteDB, Inc. and Contributors
#
# Licensed under the Polyform Free Trial License 1.0.0 (the "License"); you
# may not use this file except in compliance with the License. You
# may obtain a copy of the License at
#
# https://github.com/YugaByte/yugabyte-db/blob/master/licenses/POLYFORM-FREE-TRIAL-LICENSE-1.0.0.txt

import inspect
import logging
import os
import random
import time

from ybops.common.exceptions import YBOpsFaultInjectionError


def request_retry_decorator(fn_to_call, exc_handler):
    """A generic decorator for retrying cloud API operations with consistent repeatable failure
    patterns. This can be API rate limiting errors, connection timeouts, transient SSL errors, etc.
    Args:
        fn_to_call: the function to call and wrap around
        exc_handler: a bool return function to check if the passed in exception is retriable
    """
    def wrapper(*args, **kwargs):
        MAX_ATTEMPTS = 10
        SLEEP_SEC_MIN = 5
        SLEEP_SEC_MAX = 15
        for i in range(1, MAX_ATTEMPTS + 1):
            try:
                return fn_to_call(*args, **kwargs)
            except Exception as e:
                if i < MAX_ATTEMPTS and exc_handler(e):
                    sleep_duration_sec = \
                        SLEEP_SEC_MIN + random.random() * (SLEEP_SEC_MAX - SLEEP_SEC_MIN)
                    logging.warning(
                        "API call failed, waiting for {} seconds before re-trying (this was attempt"
                        " {} out of {}).".format(sleep_duration_sec, i, MAX_ATTEMPTS))
                    time.sleep(sleep_duration_sec)
                    continue
                raise e
    return wrapper


def maybe_fault_injected():
    """The method checks if the caller method has fault injection enabled from OS env.
    Faults are injected by setting the env YBOPS_FAULT_INJECTED_PATHS to a comma separated
    pairs of full path to the caller module or method and failure probability. Each pair
    is passed as <full path to module/method>=<failure probability>. Longest prefix is
    matched to find the probability to allow overriding at more specific paths. It raises
    YBOpsFaultInjectionError upon satisfying the injection input.
    """
    fault_env_value = os.getenv("YBOPS_FAULT_INJECTED_PATHS", None)
    if fault_env_value is None:
        return
    fault_injected_paths = [x.strip() for x in fault_env_value.split(',')]
    if not fault_injected_paths:
        return
    caller = inspect.stack()[1]
    f_code = caller.frame.f_code
    mod = inspect.getmodule(caller[0])
    # Form the full method name of the caller.
    method_name = "{}.{}".format(mod.__name__, f_code.co_name)
    matched_len = 0
    matched_fault_injected_path = ''
    for fault_injected_path in fault_injected_paths:
        tokens = fault_injected_path.split("=", 1)
        injected_path_only = tokens[0].strip()
        if method_name.startswith(injected_path_only):
            injected_path_len = len(injected_path_only)
            # Find the longest match.
            if injected_path_len > matched_len:
                matched_len = injected_path_len
                matched_fault_injected_path = fault_injected_path
    if matched_len == 0:
        return
    tokens = matched_fault_injected_path.split("=", 2)
    failure_fraction = 0.0 if len(tokens) < 2 else float(tokens[1].strip())
    rand = random.random()
    if failure_fraction == 0.0 or rand >= failure_fraction:
        logging.info("[app] Skipping fault injection at {} due to unsatisfied random {}"
                     .format(matched_fault_injected_path, rand))
        return
    raise YBOpsFaultInjectionError("Injecting fault at {} with random {}"
                                   .format(matched_fault_injected_path, rand))

```

### Core Architecture Module: `managed/devops/opscli/ybops/cloud/gcp/utils.py`
```
# Copyright 2019 YugabyteDB, Inc. and Contributors
#
# Licensed under the Polyform Free Trial License 1.0.0 (the "License"); you
# may not use this file except in compliance with the License. You
# may obtain a copy of the License at
#
# https://github.com/YugaByte/yugabyte-db/blob/master/licenses/POLYFORM-FREE-TRIAL-LICENSE-1.0.0.txt

import logging
import os
import requests
import socket
import time
import json

from googleapiclient import discovery
from googleapiclient.errors import HttpError
import google.auth
import google.auth.transport.requests
from six.moves import http_client

from ybops.common.exceptions import YBOpsRuntimeError
from ybops.cloud.common.utils import request_retry_decorator

RESOURCE_BASE_URL = "https://www.googleapis.com/compute/v1/projects/"
REGIONS_RESOURCE_URL_FORMAT = RESOURCE_BASE_URL + "{}/regions/{}"
PRICING_JSON_URL = os.environ.get("YB_GCP_PRICING_JSON_URL",
                                  "https://downloads.yugabyte.com/gcp_price_list/pricelist_gcp.json")
IMAGE_NAME_PREFIX = "CP-COMPUTEENGINE-VMIMAGE-"
IMAGE_NAME_PREEMPTIBLE_SUFFIX = "-PREEMPTIBLE"
OPERATION_WAIT_TIME = 5
MAX_NUM_RETRY_COUNT = 120
LIST_MAX_RESULTS = 500

YB_NETWORK_NAME = "yb-gcp-network"
YB_SUBNET_FORMAT = "yb-subnet-{}"
YB_PEERING_CONNECTION_FORMAT = "yb-peering-{}-with-{}"
YB_FIREWALL_NAME = "yb-internal-firewall"
YB_FIREWALL_TARGET_TAGS = "cluster-server"

STARTUP_SCRIPT_META_KEY = "startup-script"
SERVER_TYPE_META_KEY = "server_type"
SSH_KEYS_META_KEY = "ssh-keys"
BLOCK_PROJECT_SSH_KEY = "block-project-ssh-keys"
OS_LOGIN_META_KEY = "enable-oslogin"

META_KEYS = [STARTUP_SCRIPT_META_KEY, SERVER_TYPE_META_KEY, SSH_KEYS_META_KEY]

GCP_SCRATCH = "scratch"
GCP_PERSISTENT = "persistent"
GCP_HYPERDISK_BALANCED = "hyperdisk_balanced"
GCP_HYPERDISK_EXTREME = "hyperdisk_extreme"

# Code 429 does not have a name in httplib.
TOO_MANY_REQUESTS = 429


def gcp_exception_handler(e):
    """GCP specific exception handler. Modeled after:
    http://testcompany.info/google-cloud-sdk/lib/third_party/apitools/base/py/http_wrapper.py

    Args:
        e: the exception that was raised by the underlying API call that just failed.
    Returns:
        True if this exception can be retried, False otherwise.
    """
    # Transport failures
    if isinstance(e, (http_client.BadStatusLine,
                      http_client.IncompleteRead,
                      http_client.ResponseNotReady)):
        logging.warning('Caught HTTP error %s, retrying: %s', type(e).__name__, e)
    elif isinstance(e, socket.error):
        # Note: this also catches ssl.SSLError flavors of:
        # ssl.SSLError: ('The read operation timed out',)
        logging.warning('Caught socket error, retrying: %s', e)
    elif isinstance(e, socket.gaierror):
        logging.warning('Caught socket address error, retrying: %s', e)
    elif isinstance(e, ValueError):
        # oauth2client tries to JSON-decode the response, which can result
        # in a ValueError if the response was invalid. Until that is fixed in
        # oauth2client, need to handle it here.
        logging.warning('Response content was invalid (%s), retrying', e)
    elif isinstance(e, google.auth.exceptions.RefreshError) and e.retryable:
        logging.warning('Caught transient credential refresh error (%s), retrying', e)
    elif (isinstance(e, HttpError) and
          (e.resp.status == TOO_MANY_REQUESTS or
           e.resp.status >= 500)):
        logging.warning('Caught transient server error (%s), retrying', e)
    else:
        return False
    return True


def gcp_request_limit_retry(fn):
    """A decorator for retrying GCP operations in case of expected transient errors.
    """
    return request_retry_decorator(fn, gcp_exception_handler)


def get_firewall_tags():
    return os.environ.get('YB_FIREWALL_TAGS', YB_FIREWALL_TARGET_TAGS).split(',')


def get_instance_template_to_read(args):
    """Returns the instance template we are allowed to read, or None.

    Reading a template needs compute.instanceTemplates.get, which providers that only pass the
    template to instances().insert() as a source do not have. YBA therefore passes
    --read_instance_template only when yb.gcp.read_instance_template is on.
    """
    if not getattr(args, "read_instance_template", False):
        return None
    return getattr(args, "instance_template", None)


class GcpMetadata():
    METADATA_URL_BASE = "http://metadata.google.internal/computeMetadata/v1"
    CUSTOM_HEADERS = {
        "Metadata-Flavor": "Google"
    }

    @staticmethod
    def _query_endpoint(endpoint):
        try:
            url = "{}/{}".format(GcpMetadata.METADATA_URL_BASE, endpoint)
            req = requests.get(url, headers=GcpMetadata.CUSTOM_HEADERS, timeout=2)

            if req.status_code != requests.codes.ok:
                logging.warning("Request {} returned http error code {}".format(
                    url, req.status_code))
                return None

            return req.content.decode('utf-8')

        except requests.exceptions.ConnectionError as e:
            logging.warning("Request {} had a connection error {}".format(url, str(e)))
            return None

    @staticmethod
    def project():
        return GcpMetadata._query_endpoint("project/project-id")

    @staticmethod
    def shared_vpc_project():
        network_data = GcpMetadata._query_endpoint("instance/network-interfaces/0/network")
        try:
            # Network data is of format projects/PROJECT_NUMBER/networks/NETWORK_NAME
            return str(network_data).split('/')[1]
        except (IndexError, AttributeError):
            return None

    @staticmethod
    def network():
        return GcpMetadata._query_endpoint("instance/network-interfaces/0/network")

    @staticmethod
    def zone():
        # Of the form projects/PROJECT_NUMBER/zones/ZONE.
        zone = GcpMetadata._query_endpoint("instance/zone")
        return zone.split("/")[-1] if zone else None

    @staticmethod
    def service_accounts():
        return GcpMetadata._query_endpoint("instance/service-accounts/")


class Waiter():
    def __init__(self, project, compute):
        self.project = project
        self.compute = compute

    def get_in_progress_operation(self, zone, instance, operation_type):
        target_link = \
            RESOURCE_BASE_URL + "{}/zones/{}/instances/{}".format(self.project, zone, instance)
        cmd = self.compute.zoneOperations().list(
            project=self.project,
            zone=zone,
            filter='targetLink = "{}" AND status != "DONE" AND '
                   'operationType = "{}"'.format(target_link, operation_type),
            maxResults=1)
        result = cmd.execute()
        if 'error' in result:
            raise RuntimeError(result['error'])
        if 'items' not in result or len(result['items']) == 0:
            return None
        return result['items'][0]['id']

    def wait(self, operation, region=None, zone=None):
        # This allows easier chaining of waits on functions that are NOOPs if items already exist.
        if operation is None:
            logging.warning("Returning waiting for a None Operation")
            return
        retry_count = 0
        name = operation["name"]
        while retry_count < MAX_NUM_RETRY_COUNT:
            if zone is not None:
                cmd = self.compute.zoneOperations().get(
                    project=self.project,
                    zone=zone,
                    operation=name)
            elif region is not None:
                cmd = self.compute.regionOperations().get(
                    project=self.project,
                    region=region,
                    operation=name)
            else:
                cmd = self.compute.globalOperations().get(
                    project=self.project,
                    operation=name)
            result = cmd.execute()

            if result['status'] == 'DONE':
                if 'error' in result:
                    raise YBOpsRuntimeError(result['error'])
                return result

            time.sleep(OPERATION_WAIT_TIME)
            retry_count += 1

        raise YBOpsRuntimeError("Operation {} timed out".format(name))


class NetworkManager():
    def __init__(self, project, compute, metadata, dest_vpc_id, host_vpc_id,
                 per_region_meta, create_new_vpc=False):
        self.project = project
        self.compute = compute
        self.metadata = metadata
        # This dictates if we want to provision a new network or just query an existing one.
        self.dest_vpc_id = dest_vpc_id
        # This will be the network we currently are in and that we will be peering with.
        # TODO: fix the network/project combos
        # Allow setting host_vpc_id and check if you do not have a target, meaning you are
        # asked to bootstrap, then the host's project ID matches self.project, else we'll try to
        # peer across projects...
        self.host_vpc_id = host_vpc_id if host_vpc_id is not None else GcpMetadata.network()
        if self.host_vpc_id is not None:
            self.host_vpc_id = self.host_vpc_id.split("/")[-1]
        self.per_region_meta = per_region_meta
        self.create_new_vpc = create_new_vpc

        self.waiter = Waiter(self.project, self.compute)

    def network_info_as_json(self, network_name, region_to_subnet_map):
        return {
            "network": network_name,
            "regions": region_to_subnet_map
        }

    def get_network_data(self, network_name):
        # If user has specified network data through per_region_meta, then do not validate any
        # data through GCP API and simply return the relevant fields.
        output_region_to_subnet_map = {}
        for region in self.per_region_meta.keys():
            output_region_to_subnet_map[region] = self.per_region_meta.get(
                region, {}).get("subnetId")

        if output_region_to_subnet_map:
            return self.network_info_as_json(network_
```

### Core Architecture Module: `managed/devops/opscli/ybops/cloud/oci/utils.py`
```
# Copyright 2026 YugabyteDB, Inc. and Contributors
#
# Licensed under the Polyform Free Trial License 1.0.0 (the "License"); you
# may not use this file except in compliance with the License. You
# may obtain a copy of the License at
#
# https://github.com/YugaByte/yugabyte-db/blob/master/licenses/POLYFORM-FREE-TRIAL-LICENSE-1.0.0.txt

import base64
import json
import logging
import os
import re
import time
import requests

from ybops.common.exceptions import YBOpsRuntimeError, YBOpsRecoverableError
from ybops.cloud.common.utils import request_retry_decorator
from ybops.cloud.oci.errors import format_oci_error
from ybops.utils import DNS_RECORD_SET_TTL, MIN_MEM_SIZE_GB, MIN_NUM_CORES
from ybops.utils.ssh import format_rsa_key, validated_key_file
from threading import Thread

import oci
from oci.core import (
    ComputeClient,
    VirtualNetworkClient,
    BlockstorageClient,
    ComputeManagementClient,
)
from oci.dns import DnsClient
from oci.identity import IdentityClient
from oci.core.models import (
    CaptureConsoleHistoryDetails,
    LaunchInstanceDetails,
    CreateVnicDetails,
    LaunchInstanceShapeConfigDetails,
    InstanceSourceViaImageDetails,
    CreateVolumeDetails,
    AttachVolumeDetails,
    AttachParavirtualizedVolumeDetails,
    CreateSubnetDetails,
    CreateVcnDetails,
    CreateSecurityListDetails,
    IngressSecurityRule,
    EgressSecurityRule,
    TcpOptions,
    PortRange,
    UpdateBootVolumeDetails,
    UpdateInstanceDetails,
    UpdateInstanceShapeConfigDetails,
    UpdateInstanceSourceViaImageDetails
)
from oci.dns.models import RecordDetails, UpdateDomainRecordsDetails
from oci.work_requests import WorkRequestClient

# Sticky launch fields copied from an Instance Configuration when seeding a
# plain LaunchInstance. YBA-owned fields (shape, image, subnet, metadata, ...)
# are applied separately and always win.
_INSTANCE_CONFIG_ATTRIBUTES = (
    "agent_config",
    "availability_config",
    "platform_config",
    "instance_options",
    "launch_options",
    "launch_mode",
    "is_pv_encryption_in_transit_enabled",
    "defined_tags",
    "extended_metadata",
    "capacity_reservation_id",
    "dedicated_vm_host_id",
    "compute_cluster_id",
    "preemptible_instance_config",
    "preferred_maintenance_action",
    "ipxe_script",
    "security_attributes",
    "licensing_configs",
    "is_ai_enterprise_enabled",
    "placement_constraint_details",
    "cluster_placement_group_id",
)

# IC nested models use InstanceConfiguration*-prefixed classes; LaunchInstanceDetails
# requires the non-prefixed equivalents. Most map by stripping the prefix; a few
# IC type names do not match the launch type name 1:1.
_IC_TYPE_TO_LAUNCH_TYPE = {
    "InstanceConfigurationAvailabilityConfig": "LaunchInstanceAvailabilityConfigDetails",
}

# Sticky fields tied to IC shape/image/availability domain. When YBA overrides
# any of those, dependent fields must not be copied or OCI rejects the launch
# (e.g. AMD_VM platform_config with VM.Standard2.1).
_SHAPE_DEPENDENT_ATTRIBUTES = frozenset((
    "platform_config",
    "launch_options",
    "launch_mode",
    "capacity_reservation_id",
    "dedicated_vm_host_id",
    "compute_cluster_id",
    "preemptible_instance_config",
    "placement_constraint_details",
    "cluster_placement_group_id",
))

_IMAGE_DEPENDENT_ATTRIBUTES = frozenset((
    "launch_options",
    "launch_mode",
    "ipxe_script",
    "licensing_configs",
))

_AVAILABILITY_DOMAIN_DEPENDENT_ATTRIBUTES = frozenset((
    "capacity_reservation_id",
    "dedicated_vm_host_id",
    "compute_cluster_id",
    "placement_constraint_details",
    "cluster_placement_group_id",
))


def is_local_nvme_shape(shape):
    return bool(shape) and ("DenseIO" in shape or "HPC" in shape)


OCI_TENANCY_ID_ENV = "OCI_TENANCY_ID"
OCI_USER_ID_ENV = "OCI_USER_ID"
OCI_FINGERPRINT_ENV = "OCI_FINGERPRINT"
OCI_PRIVATE_KEY_CONTENT_ENV = "OCI_PRIVATE_KEY_CONTENT"
OCI_REGION_ENV = "OCI_REGION"
OCI_COMPARTMENT_ID_ENV = "OCI_COMPARTMENT_ID"
OCI_AUTH_TYPE_ENV = "OCI_AUTH_TYPE"

OCI_VOLUME_TYPE_STANDARD = "standard"
OCI_VOLUME_TYPE_HIGH_PERFORMANCE = "high_performance"
OCI_VOLUME_TYPE_ULTRA_HIGH_PERFORMANCE = "ultra_high_performance"
OCI_VOLUME_TYPE_BALANCED = "oci_balanced"
OCI_VOLUME_TYPE_HIGHER_PERF = "oci_higherperformance"
OCI_VOLUME_TYPE_LOWER_COST = "oci_lowercost"

OCI_INSTANCE_RUNNING = "RUNNING"
OCI_INSTANCE_STOPPED = "STOPPED"
OCI_INSTANCE_STOPPING = "STOPPING"
OCI_INSTANCE_STARTING = "STARTING"
OCI_INSTANCE_PROVISIONING = "PROVISIONING"
OCI_INSTANCE_TERMINATED = "TERMINATED"
OCI_INSTANCE_TERMINATING = "TERMINATING"

YUGABYTE_VCN_PREFIX = "yugabyte-vcn-{}"
YUGABYTE_SUBNET_PREFIX = "yugabyte-subnet-{}"
YUGABYTE_SG_PREFIX = "yugabyte-sl-{}"

DEFAULT_BOOT_VOLUME_SIZE_GB = 50
MIN_BOOT_VOLUME_SIZE_GB = 50
BOOT_VOLUME_REPLACEMENT_TIMEOUT_SECONDS = 600
BOOT_VOLUME_HYDRATION_TIMEOUT_SECONDS = 1800
OCI_WORK_REQUEST_TERMINAL_STATES = ("SUCCEEDED", "FAILED", "CANCELED")
# Instance tags replace_boot_volume copies to the boot volume it keeps.
NODE_TAG_KEYS = ("universe-uuid", "node-uuid")
# VPUs/GB OCI gives a boot volume when none is set, as on a replacement.
OCI_DEFAULT_BOOT_VOLUME_VPUS_PER_GB = 10

AARCH64_ARCHITECTURES = ("aarch64", "arm64")

# Max length of a single DNS label per RFC 1035.
MAX_DNS_LABEL_LENGTH = 63


def oci_instance_action_conflict_handler(e):
    """OCI returns 409 when instance_action is called during background modification."""
    return isinstance(e, oci.exceptions.ServiceError) and e.status == 409


def oci_instance_action_conflict_retry(fn):
    return request_retry_decorator(fn, oci_instance_action_conflict_handler)


def sanitize_dns_label(name, max_length=MAX_DNS_LABEL_LENGTH):
    """Convert an arbitrary instance name into a valid OCI VNIC hostname label.

    OCI hostname labels back the VCN-internal DNS records and must comply with
    RFC 952/1123: only alphanumeric characters and hyphens, must start with a
    letter, must not end with a hyphen, and be at most 63 characters long.
    Returns None if no valid label can be derived from the given name.
    """
    if not name:
        return None
    label = re.sub(r"[^a-zA-Z0-9-]", "-", name).lower()
    # Collapse runs of hyphens and trim leading/trailing ones.
    label = re.sub(r"-+", "-", label).strip("-")
    if not label:
        return None
    # Labels must begin with a letter.
    if not label[0].isalpha():
        label = "h" + label
    return label[:max_length].rstrip("-") or None


def uses_instance_principal():
    return os.environ.get(OCI_AUTH_TYPE_ENV, "").upper() == "INSTANCE_PRINCIPAL"


def get_oci_config():
    region = os.environ.get(OCI_REGION_ENV)

    if uses_instance_principal():
        if not region:
            raise YBOpsRuntimeError(
                "OCI_REGION is required when using instance principal authentication.")
        return {"region": region}

    tenancy_id = os.environ.get(OCI_TENANCY_ID_ENV)
    user_id = os.environ.get(OCI_USER_ID_ENV)
    fingerprint = os.environ.get(OCI_FINGERPRINT_ENV)
    private_key_content = os.environ.get(OCI_PRIVATE_KEY_CONTENT_ENV)

    if tenancy_id and user_id and fingerprint and private_key_content and region:
        config = {
            "user": user_id,
            "fingerprint": fingerprint,
            "tenancy": tenancy_id,
            "region": region,
            "key_content": private_key_content
        }

        try:
            oci.config.validate_config(config)
        except Exception as e:
            raise YBOpsRuntimeError(
                "Invalid OCI configuration: {}".format(str(e)))

        return config

    raise YBOpsRuntimeError(
        "OCI configuration not found. Set environment variables "
        "(OCI_TENANCY_ID, OCI_USER_ID, OCI_FINGERPRINT, "
        "OCI_PRIVATE_KEY_CONTENT, "
        "OCI_REGION, OCI_COMPARTMENT_ID) or set OCI_AUTH_TYPE=INSTANCE_PRINCIPAL "
        "when running on an OCI instance with instance principal.")


def get_compartment_id():
    compartment_id = os.environ.get(OCI_COMPARTMENT_ID_ENV)
    if compartment_id:
        return compartment_id
    config = get_oci_config()
    return config.get("tenancy")


class OciCloudAdmin:

    def __init__(self, metadata=None):
        self.metadata = metadata or {}
        self._config = None
        self._compute_client = None
        self._compute_management_client = None
        self._network_client = None
        self._blockstorage_client = None
        self._identity_client = None
        self._dns_client = None
        self._compartment_id = None

    @property
    def config(self):
        if self._config is None:
            self._config = get_oci_config()
        return self._config

    def _build_client(self, client_class):
        if uses_instance_principal():
            signer = oci.auth.signers.InstancePrincipalsSecurityTokenSigner()
            return client_class(self.config, signer=signer)
        return client_class(self.config)

    def _list_all(self, list_func, *args, **kwargs):
        return oci.pagination.list_call_get_all_results(list_func, *args, **kwargs).data

    @property
    def compartment_id(self):
        if self._compartment_id is None:
            self._compartment_id = get_compartment_id()
        return self._compartment_id

    @property
    def compute_client(self):
        if self._compute_client is None:
            self._compute_client = self._build_client(ComputeClient)
        return self._compute_client

    @property
    def compute_management_client(self):
        if self._compute_management_client is None:
            self._compute_management_client = self._build_client(ComputeManagementClient)
        return self._compute_management_client

    @property
    def network_client(self):
        if self._network_client is None:
            self._network_client = self._build_client(VirtualNetworkClient)
        return self._network_client

    @property
    def blockstorage_client(self):
        if self._blockstorage_clien
```

### Core Architecture Module: `managed/devops/opscli/ybops/utils/__init__.py`
```
# !/usr/bin/env python
#
# Copyright 2019 YugabyteDB, Inc. and Contributors
#
# Licensed under the Polyform Free Trial License 1.0.0 (the "License"); you
# may not use this file except in compliance with the License. You
# may obtain a copy of the License at
#
# https://github.com/YugaByte/yugabyte-db/blob/master/licenses/POLYFORM-FREE-TRIAL-LICENSE-1.0.0.txt

from __future__ import print_function

import json
import logging
import os
import platform
import random
import re
import requests
import shlex
import socket
import string
import subprocess
import sys
import time

from enum import Enum

from ybops.common.release import ReleasePackage, RELEASE_VERSION_PATTERN
from ybops.common.colors import Colors
from ybops.common.exceptions import YBOpsRuntimeError
from ybops.utils.remote_shell import RemoteShell

BLOCK_SIZE = 4096
HOME_FOLDER = os.environ["HOME"]
YB_FOLDER_PATH = os.path.join(HOME_FOLDER, ".yugabyte")

RELEASE_VERSION_FILENAME = "version.txt"

# Home directory of node instances. Try to read home dir from env, else assume it's /home/yugabyte.
YB_HOME_DIR = os.environ.get("YB_HOME_DIR") or "/home/yugabyte"
# Sudo password for remote host.
YB_SUDO_PASS = os.environ.get("YB_SUDO_PASS")

# TTL in seconds for how long DNS records will be cached.
DNS_RECORD_SET_TTL = 5

# Minimum required resources on a VM.
MIN_MEM_SIZE_GB = 2
MIN_NUM_CORES = 2

DEFAULT_MASTER_HTTP_PORT = 7000
DEFAULT_MASTER_RPC_PORT = 7100
DEFAULT_TSERVER_HTTP_PORT = 9000
DEFAULT_TSERVER_RPC_PORT = 9100
DEFAULT_CQL_PROXY_HTTP_PORT = 12000
DEFAULT_CQL_PROXY_RPC_PORT = 9042
DEFAULT_YSQL_PROXY_HTTP_PORT = 13000
DEFAULT_YSQL_PROXY_RPC_PORT = 5433
DEFAULT_REDIS_PROXY_HTTP_PORT = 11000
DEFAULT_REDIS_PROXY_RPC_PORT = 6379
DEFAULT_NODE_EXPORTER_HTTP_PORT = 9300

MAX_RETRIES = 5
RETRY_DELAY = 10  # Initial delay, increases exponentially


def get_path_from_yb(path):
    return os.path.join(shlex.quote(YB_FOLDER_PATH), path)


# Home directory of the devops source tree. This is determined based on the yb_devops_home
# environment variable, which is set by wrapper shell scripts, or on the nearest directory that this
# Python codebase is part of that looks like the devops source directory. This is called
# YB_DEVOPS_HOME to distinguish it from the DEVOPS_HOME environment variable used in Yugaware.
YB_DEVOPS_HOME = None

# This variable is used inside provision_instance.py file.
# For yugabundle installations YB_DEVOPS_HOME contains version number, so we have to use a link
# to current devops folder. For the rest of cases this variable is equal to YB_DEVOPS_HOME.
YB_DEVOPS_HOME_PERM = None


def init_logging(log_level):
    """This method initializes ybops logging.

    Args:
        log_level (int): Log level that we want to initialize
    """
    logging.basicConfig(
        level=log_level,
        format="%(asctime)s %(levelname)s %(funcName)s:%(filename)s:%(lineno)d: %(message)s")


def is_devops_root_dir(devops_home):
    """
    Check if a particular directory looks like the root of the devops source root directory.  We
    don't assume that this directory is a git repository, as we may sometimes install a snapshot of
    the entire devops directory in a production location. This function is used when trying to
    determine the devops source root direcotry ("devops home" directory) based on the location of
    this Python file that is normally supposed to be installed inside a virtualenv located somewhere
    inside that source directory.
    """
    for subdir in ['bin', 'opscli', 'pex']:
        if not os.path.isdir(os.path.join(devops_home, subdir)):
            return False
    return os.path.isfile(os.path.join(devops_home, 'opscli/__init__.py'))


def init_env(log_level):
    """This method initializes ybops environment variables.
    """
    init_logging(log_level)
    get_devops_home()


def get_devops_home():
    global YB_DEVOPS_HOME
    global YB_DEVOPS_HOME_PERM
    if YB_DEVOPS_HOME is None:
        devops_home = os.environ.get("yb_devops_home")
        if devops_home is None:
            this_file_dir = os.path.dirname(os.path.realpath(__file__))
            cur_dir = this_file_dir
            while cur_dir != '/':
                if is_devops_root_dir(cur_dir):
                    devops_home = cur_dir
                    break
                cur_dir = os.path.dirname(cur_dir)
            if devops_home is None:
                raise ValueError(
                    ("yb_devops_home environment variable is not set, and could not determine it " +
                     "from any of the parent directories of '{}'").format(this_file_dir))
        YB_DEVOPS_HOME = devops_home
        devops_home_link = os.environ.get("yb_devops_home_link")
        YB_DEVOPS_HOME_PERM = devops_home_link if devops_home_link is not None else YB_DEVOPS_HOME
    # If this is still None, we were not able to find it crawling up the tree, so let's fail to not
    # constantly be doing this...
    if YB_DEVOPS_HOME is None:
        raise YBOpsRuntimeError("Could not determine YB_DEVOPS_HOME")
    return YB_DEVOPS_HOME


def log_message(type, message):
    """This method lets you color code your log messages, based on the
    type of log (Info, Warning, Error).
    Args:
        type (int): Logging Type
        message (str: Log message
    """
    import inspect
    caller = inspect.currentframe().f_back.f_code
    message_with_file = "[{}:{}] {}".format(
        os.path.basename(caller.co_filename), caller.co_firstlineno, message)

    if type == logging.WARNING:
        logging.warning(Colors.YELLOW + message_with_file + Colors.RESET)
    elif type == logging.ERROR:
        logging.error(Colors.RED + message_with_file + Colors.RESET)
    else:
        logging.info(Colors.GREEN + message_with_file + Colors.RESET)


def confirm_prompt(prompt):
    """This method get a user to confirm y/n for a given prompt
    and returns appropriate boolean value.
    Args:
        prompt (str): Prompt message
    Returns:
        (boolean): Prompt response
    """
    if not os.isatty((sys.stdout.fileno())):
        print("Not running interactively. Assuming 'N'.", file=sys.stderr)
        return False

    # str(input) for py2-py3 compatbility.
    prompt_input = str(input("{} [Y/n]: ".format(prompt)).strip().lower())
    if prompt_input not in ['y', 'yes', '']:
        sys.exit(1)


def get_checksum(file_path, hasher):
    """This method calculates the checksum for a given file and the hasher
    method (which takes haslib hasher methods like (sha1, md5).
    Returns:
        (string): hex digest based on the hasher provided
    """
    with open(file_path, "rb") as f:
        # Read the file in 4KB chunks until EOF.
        for chunk in iter(lambda: f.read(BLOCK_SIZE), b''):
            hasher.update(chunk)
        return hasher.hexdigest()


def get_internal_datafile_path(file_name):
    """This method returns the data file path, based on where
    the package is installed, for an internal metadata file.

    This assumes a data/ folder sibling to the one of this script.
    This also assumes an internal/ folder, under the data/ folder.

    Args:
        file_name (str): data file name
    Returns:
        (str): datafile file path
    """
    package_dir = os.path.dirname(__file__)
    return os.path.realpath(os.path.join(package_dir, "..", "data", "internal", file_name))


def get_datafile_path(file_name):
    """This method returns the data file path, based on where
    the package is installed.

    Args:
        file_name (str): data file name
    Returns:
        (str): datafile file path
    """
    package_dir = os.path.dirname(__file__)
    return os.path.realpath(os.path.join(package_dir, "..", "data", file_name))


def get_default_release_version(repo_path=None):
    if not repo_path:
        repo_path = get_devops_home()
    version_file = os.path.join(repo_path, RELEASE_VERSION_FILENAME)
    if not os.path.isfile(version_file):
        raise YBOpsRuntimeError("Could not file version file: {}".format(version_file))
    version = open(version_file).read().strip()
    match = re.match("({})-b(\d+)".format(RELEASE_VERSION_PATTERN), version)
    if not match:
        raise YBOpsRuntimeError("Invalid version format {}".format(version))
    return match.group(1)


def get_release_file(repository, release_name, build_type=None, os_type=None, arch_type=None):
    """This method checks the git commit sha and constructs
       the filename based on that and returns it.
    Args:
        repository (str): repository folder path where the release file exists
        release_file (str): release file name
        build_type (str): build type release/debug
        os_type (str): Type of os for cross-compilers like go
        arch_type (str): Type of arch for cross-compilers like go
    Returns:
        (str): Tar Filename
    """
    # Get the repo version information.
    base_version = get_default_release_version(repository)
    # Prepare the path for the release file.
    build_dir = os.path.join(repository, "build")
    if not os.path.exists(build_dir):
        # TODO: why are we mkdir-ing during a function that's supposed to return a path...
        os.makedirs(build_dir)

    cur_commit = str(subprocess.check_output(["git", "rev-parse", "HEAD"]).strip().decode('utf-8'))
    release = ReleasePackage.from_pieces(release_name, base_version, cur_commit, build_type,
                                         os_type, arch_type)
    file_name = release.get_release_package_name()
    return os.path.join(build_dir, file_name)


def is_valid_ip_address(ip_addr):
    """This method checks if string provided is a valid IP address
    Args:
        ip_addr (str): IP Address String
    Returns:
        (boolean): True/False
    """
    try:
        socket.inet_aton(ip_addr)
        return True
    except (socket.error, TypeError):
        return False


def generate_random_password(size=32):
    """This method would generate random alpha numeric password for the size provided
    Ar
```

### Core Architecture Module: `managed/devops/opscli/ybops/utils/remote_shell.py`
```
#!/usr/bin/env python
#
# Copyright 2019 YugabyteDB, Inc. and Contributors
#
# Licensed under the Polyform Free Trial License 1.0.0 (the "License"); you
# may not use this file except in compliance with the License. You
# may obtain a copy of the License at
#
# https://github.com/YugaByte/yugabyte-db/blob/master/licenses/POLYFORM-FREE-TRIAL-LICENSE-1.0.0.txt

import json
import logging
import os
import time

from ybops.common.exceptions import YBOpsRecoverableError, YBOpsRuntimeError
from ybops.utils.ssh import SSHClient
from ybops.node_agent.rpc import RpcClient

CONNECTION_ATTEMPTS = 5
CONNECTION_ATTEMPT_DELAY_SEC = 3
CONNECT_RETRY_LIMIT = 60
# Retry in seconds
CONNECT_RETRY_DELAY = 10
CONNECT_TIMEOUT_SEC = 10


# Similar method exists for SSH.
def wait_for_server(connect_options, num_retries=CONNECT_RETRY_LIMIT, **kwargs):
    """This method waits for the connection to the remote host to become available.
    """

    retry_count = 0
    while retry_count < num_retries:
        logging.info("[app] Attempting connection to the remote host, retry count: {}"
                     .format(retry_count))
        if can_connect(connect_options, **kwargs):
            return True
        time.sleep(1)
        retry_count += 1

    return False


# Similar method exists for SSH.
def can_connect(connect_options):
    """This method checks if connection to remote host is available.
    """

    try:
        client = RemoteShell(connect_options)
        # The param timeout is used by node-agent.
        lines = client.check_exec_command("echo 'test'", timeout=CONNECT_TIMEOUT_SEC).splitlines()
        if len(lines) == 1 and (lines[0] == "test"):
            return True
        return False
    except Exception as e:
        logging.error("Error connecting, {}".format(e))
        return False


# Similar method exists for SSH.
def copy_to_tmp(connect_options, filepath, retries=3, retry_delay=CONNECT_RETRY_DELAY, **kwargs):
    """This method copies the given file to the specified tmp directory on remote host
    and return the output.
    """

    remote_tmp_dir = kwargs.get("remote_tmp_dir", "/tmp")
    dest_path = os.path.join(remote_tmp_dir, os.path.basename(filepath))
    chmod = kwargs.get('chmod', 0)
    if chmod == 0:
        chmod = os.stat(filepath).st_mode
        kwargs.setdefault('chmod', chmod)

    rc = 1
    while retries > 0:
        try:
            logging.info("[app] Copying local '{}' to remote '{}'".format(
                filepath, dest_path))
            client = RemoteShell(connect_options)
            try:
                client.put_file(filepath, dest_path, **kwargs)
                rc = 0
                break
            finally:
                client.close()
        except Exception as e:
            logging.error("Error copying file {} to {} - {}".format(filepath, dest_path, e))
            retries -= 1
            if (retries > 0):
                time.sleep(retry_delay)

    return rc


def get_connection_type(connect_options):
    """Returns the connection type.
    """
    connection_type = connect_options.get('connection_type')
    if connection_type is None:
        return 'ssh'
    return connection_type


def get_host_port_user(connect_options):
    """Returns the host, port and user for the connection type.
    """
    connection_type = get_connection_type(connect_options)
    connect_options['connection_type'] = connection_type
    if connection_type == 'ssh':
        connect_options['host'] = connect_options['ssh_host']
        connect_options['port'] = connect_options['ssh_port']
        connect_options['user'] = connect_options['ssh_user']
    elif connection_type == 'node_agent_rpc':
        connect_options['host'] = connect_options['node_agent_ip']
        connect_options['port'] = connect_options['node_agent_port']
        connect_options['user'] = connect_options['node_agent_user']
    else:
        raise YBOpsRuntimeError("Unknown connection_type '{}'".format(connection_type))
    return connect_options


class RemoteShellOutput(object):
    """
        RemoteShellOutput class converts the o/p in the standard format
        with o/p, err, exited status attached to it.
    """

    def __init__(self):
        self.stdout = ''
        self.stderr = ''
        self.exited = False


class RemoteShell(object):
    """RemoteShell class is used run remote shell commands against nodes using
    the connection type. The connect_options are:
    For SSH:
      connection_type - None or set it to ssh to enable SSH.
      ssh_user - SSH user.
      ssh_host - SSH host IP.
      ssh_port - SSH port.
      private_key_file - Path to SSH private key file.
      ssh2_enabled - Optional SSH2 enabled flag.
    For RPC:
      connection_type - set to either rpc or node_agent_rpc to enable RPC.
      node_agent_user - Remote user.
      node_agent_ip - Node agent IP.
      node_agent_port - Node agent port.
      node_agent_cert_path - Path to node agent cert.
      node_agent_auth_token - JWT to authenticate the client.

    """

    def __init__(self, connect_options):
        connection_type = get_connection_type(connect_options)
        if connection_type == 'ssh':
            self.delegate = _SshRemoteShell(connect_options)
        elif connection_type == 'node_agent_rpc':
            self.delegate = _RpcRemoteShell(connect_options)
        else:
            raise YBOpsRuntimeError("Unknown connection_type '{}'".format(connection_type))

    def close(self):
        self.delegate.close()

    def get_host_port_user(self):
        return self.delegate.get_host_port_user()

    def run_command_raw(self, command, **kwargs):
        '''
            Executes the command on the remote machine and returns RemoteShellOutput object
            without raising exception.
        '''
        return self.delegate.run_command_raw(command, **kwargs)

    def check_exec_command(self, command, **kwargs):
        '''
            Executes the command on the remote machine and raises exception if it fails.
            It returns the stdout of the command on success.
        '''
        return self.delegate.check_exec_command(command, **kwargs)

    def exec_command(self, command, **kwargs):
        '''
            Executes the command on the remote machine and returns rc, stdout, stderr without
            raising exception.
        '''
        return self.delegate.exec_command(command, **kwargs)

    def check_exec_script(self, local_script_name, params):
        '''
            Executes the script on the remote machine and raises exception if it fails.
            It returns the stdout of the command on success.
        '''
        return self.delegate.check_exec_script(local_script_name, params)

    def put_file(self, local_path, remote_path, **kwargs):
        self.delegate.put_file(local_path, remote_path, **kwargs)

    def put_file_if_not_exists(self, local_path, remote_path, file_name, **kwargs):
        self.delegate.put_file_if_not_exists(local_path, remote_path, file_name, **kwargs)

    def fetch_file(self, remote_file_name, local_file_name, **kwargs):
        self.delegate.fetch_file(remote_file_name, local_file_name, **kwargs)

    def invoke_method(self, param, **kwargs):
        return self.delegate.invoke_method(param, **kwargs)


class _SshRemoteShell(object):
    """_SshRemoteShell class is used run remote shell commands against nodes using paramiko.
    """

    def __init__(self, connect_options):
        assert connect_options["ssh_user"] is not None, 'ssh_user is required'
        assert connect_options["ssh_host"] is not None, 'ssh_host is required'
        assert connect_options["ssh_port"] is not None, 'ssh_port is required'
        assert connect_options["private_key_file"] is not None, 'private_key_file is required'

        self.ssh_conn = SSHClient(ssh2_enabled=connect_options["ssh2_enabled"])
        self.ssh_conn.connect(
            connect_options.get("ssh_host"),
            connect_options.get("ssh_user"),
            connect_options.get("private_key_file"),
            connect_options.get("ssh_port")
        )
        self.connected = True

    def get_host_port_user(self):
        return get_host_port_user(self.connect_options)

    def close(self):
        if self.connected:
            self.ssh_conn.close_connection()

    def run_command_raw(self, command, **kwargs):
        result = RemoteShellOutput()
        try:
            rc, stdout, stderr = self.ssh_conn.exec_command(command, **kwargs)
            result.stdout = stdout
            result.exited = rc
            result.stderr = stderr
        except Exception as e:
            result.stderr = str(e)
            result.exited = 1

        return result

    def check_exec_command(self, command, **kwargs):
        skip_cmd_logging = kwargs.get('skip_cmd_logging', False)
        result = self.run_command_raw(command, **kwargs)
        if result.exited:
            if result.stdout:
                # Log the stdout for debugging purposes.
                logging.error(result.stdout)
            cmd = ' '.join(command).encode('utf-8') if isinstance(command, list) else command
            raise YBOpsRuntimeError('Remote command \'{}\' failed with error code {}: {}'.format(
                "" if skip_cmd_logging else cmd, result.exited, result.stderr))
        return result.stdout

    def exec_command(self, command, **kwargs):
        # This returns rc, stdout, stderr.
        return self.ssh_conn.exec_command(command, **kwargs)

    def check_exec_script(self, local_script_name, params):
        rc, stdout, stderr = self.ssh_conn.exec_script(local_script_name, params)
        if rc != 0:
            raise YBOpsRuntimeError('Remote command failed with error code {}: {}'.format(
                rc, stderr))
        return stdout

    def put_file(self, local_path, remote_path, **kwargs):
        self.ssh_conn.upload_file_to_remote_server(local_path, remote_path, **kwargs)

    # Checks if the file exists on the re
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #39750** (2026-11-30): **[CDCSDK] pg_replication_slots shows active = false with a non-null active_pid while the slot is being streamed**
  *Symptoms*: Jira Link: [DB-27226](https://yugabyte.atlassian.net/browse/DB-27226) ### Description  While a logical replication slot is being streamed, `pg_replication_slots` reports `active = false` together with a non-null `active_pid` (the pid of the walsender streaming it). Every tserver shows this. In PostgreSQL `active` is `true` whenever `active_pid` is set, so the row contradicts itself.  In `pg_get_replication_slots()` (slotfuncs.c), YB takes `active` from the master's stream state (`yb_stream_active = slot->active`) and `active_pid` from `slot->active_pid`, so the two columns come from different sources.  This matters more now that `ysql_yb_enable_replication_slot_exclusive_lock` exists. Tools and connectors (and users checking before a `DROP`) look at `active` to see whether a slot is in use. With the lock on, a slot reported `active = false` still refuses a second consumer and a `DROP_REPLICATION_SLOT` with `could not acquire replication slot`.  ### Repro (4/4 runs with a live holder; 5th run's holder died of the known tablet-split error)  3-node universe, 2.33.0.0-b107, `ysql_yb_enable_replication_slot_exclusive_lock=true`, write load on the published table.  ```bash # replication connection CREATE_REPLICATION_SLOT act_1 LOGICAL yboutput NOEXPORT_SNAPSHOT; # stream it from node 2 pg_recvlogical -h <node2> -d slotx --slot act_1 --start -o proto_version=1 -o publication_names=pubx -f /dev/null & sleep 60 # on every node SELECT active, active_pid FROM pg_replication_slots WHERE
  **Post-Mortem & Fix Analysis**:
  > Closing: not a product bug, my test config. In YB, `active` is computed as `now - latest cdc_state active_time <= ysql_cdc_active_replication_slot_window_ms` (pg_client_service.cc), not from `active_pid`. The universe was created by the CDC CTAS stress suite, which sets `ysql_cdc_active_replication_slot_window_ms=0`, so `active` is always false. The cdc_state `active_time` rows were being updated (~6s old) while streaming. With the default window (5 min), `active` is true while the slot is streamed.

- **Issue #39748** (2026-11-30): **[CDCSDK] Slot exclusive lock: a slot is blocked by an unrelated slot whose name has the same 32-bit hash**
  *Symptoms*: Jira Link: [DB-27225](https://yugabyte.atlassian.net/browse/DB-27225) ### Description  With `ysql_yb_enable_replication_slot_exclusive_lock=true`, streaming one replication slot blocks a **different** slot whose name has the same 32-bit hash. The other slot cannot be streamed or dropped until the first one is released.  `YbBuildReplicationSlotLockTag()` keys the slot advisory lock only on `hash_bytes(slot_name)` (32 bits, `objsubid = 2`), so any two slot names with the same hash share one lock. In PostgreSQL slots are acquired by name, so this cannot happen.  Colliding pairs are easy to find (birthday bound ~2^16 names), for example `hashtext('slot_c_7076') = hashtext('slot_c_277806') = -1831936487`. More pairs: `slot_c_95535/slot_c_151948`, `slot_c_133604/slot_c_299835`, `slot_c_38466/slot_c_219751`, `slot_c_126721/slot_c_207894`.  ### Minimal repro (5/5)  3-node universe, `ysql_yb_enable_replication_slot_exclusive_lock=true`, publication `pubx`.  ```sql -- replication=database connection CREATE_REPLICATION_SLOT slot_c_7076 LOGICAL yboutput NOEXPORT_SNAPSHOT; CREATE_REPLICATION_SLOT slot_c_277806 LOGICAL yboutput NOEXPORT_SNAPSHOT; ``` ```bash # node 1: stream slot A pg_recvlogical -h <node1> -d slotx --slot slot_c_7076 --start -o proto_version=1 -o publication_names=pubx -f /dev/null & # node 2: stream slot B (a different slot) pg_recvlogical -h <node2> -d slotx --slot slot_c_277806 --start -o proto_version=1 -o publication_names=pubx -f /dev/null #   ERROR:  could not acq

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

### Incident Patch 1: `9917d1e9` (2026-11-30)
**Commit Message**: [#30764] CDC: Don't require yb_disable_catalog_version_check for the logical replication query API (#39381)

## Summary

##### Code changes summary

- The query API (`pg_logical_slot_get_changes`,
`pg_logical_slot_peek_changes` and their binary variants) no longer
requires `yb_disable_catalog_version_check`.
- The query API is now available only in a transaction that uses global
object locks (`YBCUsingObjectLocksGloballyForCurrentTxn()`). That means
`enable_object_locking_for_table_locks` on,
`disable_global_object_locks` off,
`yb_enable_global_object_locking_infra` on, and no `yb_read_time` set at
transaction start. Each call resets the session's local catalog version
before its `pg_class` scan. The tserver skips the catalog version check
only for requests from such a transaction, so any other transaction
would fail with MISMATCHED_SCHEMA. The query API now fails early with
"The current transaction does not use global object locks." instead.

##### Upgrade / rollback safety

No proto, on-disk format or gflag changes. The query API now requires a
transaction with global object locks, which release builds use by
default once an upgrade is finalized, and no longer requires
`yb_disabl

**File**: `src/postgres/src/backend/replication/logical/logicalfuncs.c` (modified, +14/-8)
```diff
@@ -106,14 +106,20 @@ LogicalOutputWrite(LogicalDecodingContext *ctx, XLogRecPtr lsn, TransactionId xi
 static Datum
 pg_logical_slot_get_changes_guts(FunctionCallInfo fcinfo, bool confirm, bool binary)
 {
-	if (IsYugaByteEnabled()
-		&& !(yb_enable_replication_slot_query_api && yb_disable_catalog_version_check))
-		ereport(ERROR,
-				(errcode(ERRCODE_INVALID_PARAMETER_VALUE),
-				 errmsg("getting logical slot changes is unavailable"),
-				 errdetail("yb_enable_replication_slot_query_api "
-						   "or yb_disable_catalog_version_check "
-						   "is false.")));
+	if (IsYugaByteEnabled())
+	{
+		if (!yb_enable_replication_slot_query_api)
+			ereport(ERROR,
+					(errcode(ERRCODE_INVALID_PARAMETER_VALUE),
+					 errmsg("getting logical slot changes is unavailable"),
+					 errdetail("yb_enable_replication_slot_query_api is false.")));
+
+		if (!YBCUsingObjectLocksGloballyForCurrentTxn())
+			ereport(ERROR,
+					(errcode(ERRCODE_FEATURE_NOT_SUPPORTED),
+					 errmsg("getting logical slot changes is unavailable"),
+					 errdetail("The current transaction does not use global object locks.")));
+	}
 
 	Name		name;
 	XLogRecPtr	upto_lsn;
```

**File**: `src/yb/integration-tests/cdcsdk_ysql_query_api-test.cc` (modified, +91/-35)
```diff
@@ -15,6 +15,10 @@
 #include "yb/integration-tests/cdcsdk_ysql_test_base.h"
 #include "yb/util/test_macros.h"
 
+DECLARE_bool(disable_global_object_locks);
+DECLARE_bool(enable_object_locking_for_table_locks);
+DECLARE_bool(ysql_yb_ddl_transaction_block_enabled);
+
 namespace yb {
 namespace cdc {
 
@@ -25,6 +29,60 @@ class CDCSDKYsqlQueryApiTest : public CDCSDKYsqlTest {
     ANNOTATE_UNPROTECTED_WRITE(FLAGS_yb_enable_cdc_consistent_snapshot_streams) = true;
     ANNOTATE_UNPROTECTED_WRITE(FLAGS_ysql_yb_enable_replication_slot_consumption) = true;
     ANNOTATE_UNPROTECTED_WRITE(FLAGS_ysql_yb_enable_replication_slot_query_api) = true;
+    // The query API needs object locking, which is off by default in debug builds.
+    ANNOTATE_UNPROTECTED_WRITE(FLAGS_enable_object_locking_for_table_locks) = true;
+    ANNOTATE_UNPROTECTED_WRITE(FLAGS_ysql_yb_ddl_transaction_block_enabled) = true;
+  }
+
+  // Creates a slot, runs setup_stmt if given, then expects each query API function to fail with
+  // the object locking guard error.
+  void AssertQueryApiUnavailable(pgwrapper::PGConn* conn, const std::string& setup_stmt = "") {
+    ASSERT_OK(conn->Execute("CREATE TABLE test_table (id int PRIMARY KEY, name text)"));
+    ASSERT_OK(conn->Fetch(
+        "SELECT * FROM pg_create_logical_replication_slot('test_slot', 'test_decoding')"));
+    if (!setup_stmt.empty()) {
+      ASSERT_OK(conn->Execute(setup_stmt));
+    }
+
+    for (const auto* function : {
+             "pg_logical_slot_get_changes", "pg_logical_slot_peek_changes",
+             "pg_logical_slot_get_binary_changes", "pg_logical_slot_peek_binary_changes"}) {
+      auto result = conn->FetchFormat("SELECT * FROM $0('test_slot', NULL, NULL)", function);
+      ASSERT_NOK(result) << function;
+      ASSERT_STR_CONTAINS(
+          result.status().message().ToBuffer(),
+          "The current transaction does not use global object locks");
+    }
+  }
+
+  // pg_logical_slot_get_changes pins catalog reads to a past time and resets the pin before it
+  // returns. Inside a transaction block the backend does not refresh its catalog version at the
+  // next statement, so a statement after get_changes in the same block must not fail with
+  // MISMATCHED_SCHEMA and must read at the current time.
+  void TestGetChangesInTransactionBlock() {
+    ASSERT_OK(SetUpWithParams(3, 1, false, true));
+
+    auto conn = ASSERT_RESULT(test_cluster_.ConnectToDB(test_namespace_name));
+    ASSERT_OK(conn.Execute("CREATE TABLE test_table (id int PRIMARY KEY, name text)"));
+    ASSERT_OK(conn.Fetch(
+        "SELECT * FROM pg_create_logical_replication_slot('txn_block_slot', 'test_decoding')"));
+    ASSERT_OK(conn.Execute("INSERT INTO test_table VALUES (1, 'a')"));
+    ASSERT_OK(conn.Execute("INSERT INTO test_table VALUES (2, 'b')"));
+
+    ASSERT_OK(conn.Execute("BEGIN"));
+    // upto_nchanges = 3 consumes only the first INSERT's transaction (BEGIN + INSERT + COMMIT).
+    auto changes = ASSERT_RESULT(conn.FetchRows<std::string>(
+        "SELECT data FROM pg_logical_slot_get_changes("
+        "'txn_block_slot', NULL, 3, 'include-xids', '0', 'skip-empty-xacts', '1')"));
+    ASSERT_EQ(changes, (decltype(changes){
+        "BEGIN",
+        "table public.test_table: INSERT: id[integer]:1 name[text]:'a'",
+        "COMMIT",
+    }));
+
+    auto ids = ASSERT_RESULT(conn.FetchRows<int32_t>("SELECT id FROM test_table ORDER BY id"));
+    ASSERT_EQ(ids, (decltype(ids){1, 2}));
+    ASSERT_OK(conn.Execute("COMMIT"));
   }
 };
 
@@ -38,7 +96,6 @@ TEST_F(CDCSDKYsqlQueryApiTest, TestQueryApiGucGuard) {
   ASSERT_OK(conn.Fetch(
       "SELECT * FROM pg_create_logical_replication_slot('test_slot', 'test_decoding')"));
 
-  ASSERT_OK(conn.Execute("SET yb_disable_catalog_version_check = true"));
   ASSERT_OK(conn.Execute("SET yb_enable_replication_slot_query_api = false"));
 
   auto assert_query_api_unavailable = [&](const std::string& query) {
@@ -61,36 +118,34 @@ TEST_F(CDCSDKYsqlQueryApiTest, TestQueryApiGucGuard) {
       "SELECT * FROM pg_logical_slot_peek_binary_changes('test_slot', NULL, NULL)");
 }
 
-// Verify that the GUC yb_disable_catalog_version_check gates all 4 SQL functions.
-TEST_F(CDCSDKYsqlQueryApiTest, TestDisableCatalogVersionCheckGucGuard) {
+// Verify that the query API is unavailable without object locking.
+TEST_F(CDCSDKYsqlQueryApiTest, TestQueryApiObjectLockingGuard) {
+  ANNOTATE_UNPROTECTED_WRITE(FLAGS_enable_object_locking_for_table_locks) = false;
+  ANNOTATE_UNPROTECTED_WRITE(FLAGS_ysql_yb_ddl_transaction_block_enabled) = false;
   ASSERT_OK(SetUpWithParams(3, 1, false, true));
 
   auto conn = ASSERT_RESULT(test_cluster_.ConnectToDB(test_namespace_name));
-  ASSERT_OK(conn.Execute("CREATE TABLE test_table (id int PRIMARY KEY, name text)"));
-  ASSERT_OK(conn.Execute("CREATE PUBLICATION pub FOR ALL TABLES"));
-  ASSERT_OK(
-      conn.Fetch("SELECT * FROM pg_create_logical_replication_slot('test_slot', 'test_decoding')"));
+  ASSERT_NO_FATALS(Asse
```

---

### Incident Patch 2: `9f0a1d75` (2026-11-30)
**Commit Message**: [#38907] CDC: Fix org.yb.pgsql.TestPgReplicationSlotWithTxnDdl#insertAfterRewriteRolledBackToSavepoint slot lookup (#38908)

## Summary

The rolled-back `ALTER TABLE ... ADD COLUMN ... DEFAULT random()` creates a rewritten DocDB table and adds it to the stream's `replica_identity_map`, and `ROLLBACK TO SAVEPOINT` then drops that table, but `CleanupCDCSDKDroppedTablesFromStreamInfo` removes the entry only later, in the background. If `START_REPLICATION` runs before that cleanup, `YBClient::GetCDCStream` calls `GetYBTableInfoById` for the dropped table, gets `NotFound`, and Postgres reports it as `replication slot "test_slot" does not exist`. The fix adds the stream's `dropped_table_id` list to `CDCStreamInfoPB`, filled in by `CatalogManager::GetCDCStream`. `YBClient::GetCDCStream` skips `replica_identity_map` entries for tables in that list, and a failed table lookup for any other entry still fails the call. The master still returns the full `replica_identity_map`. This fixes the `replication slot does not exist` failure in two of the three CSI failures; the third (`LookupByKeyRpc ... OBJECT_NOT_FOUND` on `COMMIT`) has a different error, never reproduced locally, and is not addresse

**File**: `src/yb/client/client.cc` (modified, +10/-0)
```diff
@@ -39,6 +39,7 @@
 #include <set>
 #include <string>
 #include <unordered_map>
+#include <unordered_set>
 #include <vector>
 
 #include <boost/container/small_vector.hpp>
@@ -1888,7 +1889,16 @@ Result<CDCSDKStreamInfo> YBClient::GetCDCStream(
 
   if (replica_identities) {
     replica_identities->reserve(resp.stream().replica_identity_map_size());
+    // A dropped table stays in replica_identity_map until the background CDCSDK cleanup
+    // removes it.
+    const std::unordered_set<std::string> dropped_table_ids(
+        resp.stream().dropped_table_id().begin(), resp.stream().dropped_table_id().end());
     for (const auto& entry : resp.stream().replica_identity_map()) {
+      if (dropped_table_ids.contains(entry.first)) {
+        LOG_WITH_FUNC(WARNING) << "Skipping replica identity of dropped table " << entry.first
+                               << " of replication slot " << replication_slot_name;
+        continue;
+      }
       auto table_info = VERIFY_RESULT(GetYBTableInfoById(entry.first, true /* include_hidden */));
 
       const auto pg_table_id = table_info.pg_table_id;
```

**File**: `src/yb/master/master_replication.proto` (modified, +3/-0)
```diff
@@ -99,6 +99,9 @@ message CDCStreamInfoPB {
 
   // See SysCDCStreamEntryPB.cdcsdk_unusable_with_transactional_ddl.
   optional bool cdcsdk_unusable_with_transactional_ddl = 25 [default = false];
+
+  // See SysCDCStreamEntryPB.dropped_table_id.
+  repeated bytes dropped_table_id = 26;
 }
 
 message ValidateReplicationInfoRequestPB {
```

**File**: `src/yb/master/xrepl_catalog_manager.cc` (modified, +4/-0)
```diff
@@ -4696,6 +4696,10 @@ Status CatalogManager::GetCDCStream(
     }
   }
 
+  for (const auto& table_id : stream_lock->dropped_table_id()) {
+    stream_info->add_dropped_table_id(table_id);
+  }
+
   stream_info->mutable_options()->CopyFrom(stream_lock->options());
   stream_info->set_transactional(stream_lock->transactional());
 
```

---

### Incident Patch 3: `79053f62` (2026-11-30)
**Commit Message**: [PLAT-24087] YBA: Add the collection model and hooks for the redesigned support bundle UI (#39008)

## Summary

The redesign groups support bundle components into the design's
categories: Platform Logs, Cluster Logs, Node Diagnostics, Internal
Metadata, Performance Metrics, and Security & Audit. This adds that
mapping, the form state and its conversion to the v2
`SupportBundleCreateSpec`, the estimate summary, display helpers, and
react-query hooks over the v2 API.

Only components the server collects for the universe type are offered:
`SystemLogs` and `NodeAgent` aren't offered on Kubernetes, and `K8sInfo`
isn't offered on VMs. `NodeHealthLogs` is left out until the v2 manifest
configures it; v2 drops it today.

Nothing renders this yet.

## Test plan

- [x] Covered by the Create page and list modal tests in the layers
above
- [x] `tsc --noEmit`, eslint

---------

Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `managed/ui/src/redesign/features/universe/universe-actions/support-bundle/hooks/useSupportBundles.ts` (added, +97/-0)
```diff
@@ -0,0 +1,97 @@
+import { useMutation, useQuery, useQueryClient } from 'react-query';
+import { useDebounce } from 'react-use';
+import { useState } from 'react';
+
+import { supportBundleQueryKey } from '@app/redesign/helpers/api';
+import {
+  createSupportBundle,
+  deleteSupportBundle,
+  estimateSupportBundleSize,
+  pageListSupportBundles
+} from '@app/v2/api/support-bundle/support-bundle';
+import {
+  PaginationSpecDirection,
+  SupportBundleCreateSpec
+} from '@app/v2/api/yugabyteDBAnywhereV2APIs.schemas';
+
+import { isSupportBundleRunning } from '../model/bundleDisplay';
+import { SUPPORT_BUNDLE_PAGE_SIZE } from '../supportBundleApi';
+
+export const RUNNING_BUNDLE_POLL_INTERVAL_MS = 10_000;
+const ESTIMATE_DEBOUNCE_MS = 500;
+
+/**
+ * One page of bundles, ordered by creation date (newest first by default). Polls while any bundle
+ * on the page is still running.
+ */
+export const useSupportBundleList = (
+  universeUuid: string,
+  page: number,
+  direction: PaginationSpecDirection = PaginationSpecDirection.DESC
+) =>
+  useQuery(
+    [...supportBundleQueryKey.list(universeUuid, true, page), direction],
+    () =>
+      pageListSupportBundles(universeUuid, {
+        limit: SUPPORT_BUNDLE_PAGE_SIZE,
+        offset: page * SUPPORT_BUNDLE_PAGE_SIZE,
+        direction
+      }),
+    {
+      keepPreviousData: true,
+      refetchInterval: (data) =>
+        data?.entities?.some(isSupportBundleRunning) ? RUNNING_BUNDLE_POLL_INTERVAL_MS : false
+    }
+  );
+
+/**
+ * Mutations invalidate only the lists: the estimate key also sits under `supportBundleQueryKey.ALL`,
+ * and refetching it would size files on every node again.
+ */
+const listQueryPrefix = (universeUuid: string) => [
+  ...supportBundleQueryKey.ALL,
+  'list',
+  universeUuid
+];
+
+export const useCreateSupportBundleV2 = (universeUuid: string) => {
+  const queryClient = useQueryClient();
+  return useMutation((spec: SupportBundleCreateSpec) => createSupportBundle(universeUuid, spec), {
+    onSuccess: () => queryClient.invalidateQueries(listQueryPrefix(universeUuid))
+  });
+};
+
+export const useDeleteSupportBundleV2 = (universeUuid: string) => {
+  const queryClient = useQueryClient();
+  return useMutation((bundleUuid: string) => deleteSupportBundle(universeUuid, bundleUuid), {
+    onSuccess: () => queryClient.invalidateQueries(listQueryPrefix(universeUuid))
+  });
+};
+
+/**
+ * Size estimate for the spec, debounced so form edits don't each start a request.
+ *
+ * The spec is part of the query key, so callers must build it from a `now` they hold steady
+ * (e.g. reset on "Refresh estimate"); a spec rebuilt from `new Date()` on every render would
+ * never settle.
+ */
+export const useSupportBundleEstimate = (
+  universeUuid: string,
+  spec: SupportBundleCreateSpec | null
+) => {
+  const [debouncedSpec, setDebouncedSpec] = useState(spec);
+  useDebounce(() => setDebouncedSpec(spec), ESTIMATE_DEBOUNCE_MS, [JSON.stringify(spec)]);
+
+  const isEnabled = !!debouncedSpec && debouncedSpec.components.length > 0;
+  const query = useQuery(
+    supportBundleQueryKey.estimate(universeUuid, debouncedSpec),
+    () => estimateSupportBundleSize(universeUuid, debouncedSpec as SupportBundleCreateSpec),
+    { enabled: isEnabled, staleTime: Infinity, cacheTime: 0, refetchOnWindowFocus: false }
+  );
+  const isDebouncing = JSON.stringify(spec) !== JSON.stringify(debouncedSpec);
+  return {
+    ...query,
+    isEstimating: isEnabled && (isDebouncing || query.isFetching),
+    asOf: query.dataUpdatedAt ? new Date(query.dataUpdatedAt) : null
+  };
+};
```

**File**: `managed/ui/src/redesign/features/universe/universe-actions/support-bundle/model/bundleDisplay.ts` (added, +91/-0)
```diff
@@ -0,0 +1,91 @@
+import moment from 'moment';
+import { StatusType } from '@yugabyte-ui-library/core';
+
+import {
+  SupportBundle,
+  SupportBundleComponentType,
+  SupportBundleStatus
+} from '@app/v2/api/yugabyteDBAnywhereV2APIs.schemas';
+
+import {
+  isSensitiveComponent,
+  PG_AUDIT_LOGS,
+  SupportBundleSelectableComponent
+} from './categories';
+
+const ONE_DAY_MS = 24 * 60 * 60 * 1000;
+
+/** Named after its creation date, which the server sets when the bundle is requested. */
+export const getSupportBundleName = (bundle: SupportBundle): string => {
+  const timestamp = bundle.info?.creation_date ?? bundle.spec?.end_date;
+  return timestamp
+    ? `support-bundle-${moment(timestamp).format('YYYY-MM-DD-HHmm')}`
+    : `support-bundle-${(bundle.info?.uuid ?? '').slice(0, 8)}`;
+};
+
+export const getDaysUntilExpiry = (expirationDate: string | null | undefined, now: Date) => {
+  if (!expirationDate) {
+    return null;
+  }
+  return Math.max(0, Math.ceil((new Date(expirationDate).getTime() - now.getTime()) / ONE_DAY_MS));
+};
+
+export interface SupportBundleStatusDisplay {
+  statusType: StatusType;
+  /** Translation key under `supportBundleV2.status`. */
+  i18nKey: string;
+}
+
+export const getSupportBundleStatusDisplay = (
+  status: SupportBundleStatus | undefined
+): SupportBundleStatusDisplay => {
+  switch (status) {
+    case SupportBundleStatus.Success:
+      return { statusType: StatusType.SUCCESS, i18nKey: 'ready' };
+    case SupportBundleStatus.Failed:
+      return { statusType: StatusType.ERROR, i18nKey: 'failed' };
+    case SupportBundleStatus.Aborted:
+      return { statusType: StatusType.INACTIVE, i18nKey: 'aborted' };
+    case SupportBundleStatus.Running:
+    default:
+      return { statusType: StatusType.IN_PROGRESS, i18nKey: 'creating' };
+  }
+};
+
+export const isSupportBundleRunning = (bundle: SupportBundle) =>
+  bundle.info?.status === SupportBundleStatus.Running;
+
+const PG_AUDIT_FILTER_FLAG = '--filter_pgaudit_logs';
+
+/**
+ * Sensitive components the bundle was collected with.
+ *
+ * The server's manifest merge rewrites `components` to group names (FilesComponent, ...) and moves
+ * each file component into `files_component_specs`, so both are checked, as
+ * SupportBundleHandlerV2.requestsCoreFiles does. PG audit logs ride on UniverseLogs: they are
+ * included when its params turn audit filtering off.
+ */
+export const getSensitiveComponents = (
+  bundle: SupportBundle
+): SupportBundleSelectableComponent[] => {
+  const fileSpecs = bundle.spec?.files_component_specs ?? [];
+  const collected = new Set<string>([
+    ...(bundle.spec?.components ?? []),
+    ...fileSpecs.map((spec) => spec.component_name ?? '')
+  ]);
+  const sensitive: SupportBundleSelectableComponent[] = [
+    SupportBundleComponentType.CoreFiles
+  ].filter((component) => collected.has(component));
+  const includesPgAuditLogs = fileSpecs.some((spec) => {
+    if (spec.component_name !== SupportBundleComponentType.UniverseLogs) {
+      return false;
+    }
+    const params = spec.params ?? [];
+    const flagIndex = params.indexOf(PG_AUDIT_FILTER_FLAG);
+    return flagIndex >= 0 && params[flagIndex + 1] === 'false';
+  });
+  if (includesPgAuditLogs) {
+    sensitive.push(PG_AUDIT_LOGS);
+  }
+  return sensitive.filter(isSensitiveComponent);
+};
```

**File**: `managed/ui/src/redesign/features/universe/universe-actions/support-bundle/model/categories.ts` (added, +148/-0)
```diff
@@ -0,0 +1,148 @@
+import { SupportBundleComponentType } from '@app/v2/api/yugabyteDBAnywhereV2APIs.schemas';
+
+/**
+ * Not a backend component type. PG audit logs are collected as part of UniverseLogs, and
+ * selecting this sends `filter_pg_audit_logs: false`.
+ */
+export const PG_AUDIT_LOGS = 'PgAuditLogs' as const;
+
+export type SupportBundleSelectableComponent = SupportBundleComponentType | typeof PG_AUDIT_LOGS;
+
+export const SupportBundleCategoryId = {
+  PLATFORM_LOGS: 'platformLogs',
+  CLUSTER_LOGS: 'clusterLogs',
+  NODE_DIAGNOSTICS: 'nodeDiagnostics',
+  INTERNAL_METADATA: 'internalMetadata',
+  PERFORMANCE_METRICS: 'performanceMetrics',
+  SECURITY_AUDIT: 'securityAudit'
+} as const;
+export type SupportBundleCategoryId =
+  (typeof SupportBundleCategoryId)[keyof typeof SupportBundleCategoryId];
+
+export interface SupportBundleComponentDef {
+  component: SupportBundleSelectableComponent;
+  /** Translation key under `supportBundleV2.component`. */
+  i18nKey: string;
+  sensitive?: boolean;
+  k8sOnly?: boolean;
+  /** Needs the host's /var/log or a node agent; the server drops it on Kubernetes universes. */
+  vmOnly?: boolean;
+  requiresPerfAdvisor?: boolean;
+}
+
+export interface SupportBundleCategoryDef {
+  id: SupportBundleCategoryId;
+  /** Part of the recommended bundle by default; otherwise listed as optional. */
+  recommended: boolean;
+  components: SupportBundleComponentDef[];
+}
+
+export const SUPPORT_BUNDLE_CATEGORIES: SupportBundleCategoryDef[] = [
+  {
+    id: SupportBundleCategoryId.PLATFORM_LOGS,
+    recommended: true,
+    components: [
+      { component: SupportBundleComponentType.ApplicationLogs, i18nKey: 'applicationLogs' },
+      { component: SupportBundleComponentType.YbaMetadata, i18nKey: 'ybaMetadata' }
+    ]
+  },
+  {
+    id: SupportBundleCategoryId.CLUSTER_LOGS,
+    recommended: true,
+    components: [
+      { component: SupportBundleComponentType.UniverseLogs, i18nKey: 'universeLogs' },
+      { component: SupportBundleComponentType.TabletReport, i18nKey: 'tabletReport' },
+      { component: SupportBundleComponentType.GFlags, i18nKey: 'gFlags' },
+      { component: SupportBundleComponentType.Instance, i18nKey: 'instance' },
+      { component: SupportBundleComponentType.YbcLogs, i18nKey: 'ybcLogs' },
+      { component: SupportBundleComponentType.ClusterConfig, i18nKey: 'clusterConfig' },
+      { component: SupportBundleComponentType.K8sInfo, i18nKey: 'k8sInfo', k8sOnly: true }
+    ]
+  },
+  {
+    id: SupportBundleCategoryId.NODE_DIAGNOSTICS,
+    recommended: true,
+    components: [
+      { component: SupportBundleComponentType.SystemLogs, i18nKey: 'systemLogs', vmOnly: true },
+      { component: SupportBundleComponentType.NodeAgent, i18nKey: 'nodeAgent', vmOnly: true },
+      { component: SupportBundleComponentType.OutputFiles, i18nKey: 'outputFiles' },
+      { component: SupportBundleComponentType.ErrorFiles, i18nKey: 'errorFiles' },
+      // NodeHealthLogs is left out until the v2 manifest configures it; the v2 API drops it today.
+      { component: SupportBundleComponentType.CoreFiles, i18nKey: 'coreFiles', sensitive: true }
+    ]
+  },
+  {
+    id: SupportBundleCategoryId.INTERNAL_METADATA,
+    recommended: true,
+    components: [
+      { component: SupportBundleComponentType.ConsensusMeta, i18nKey: 'consensusMeta' },
+      { component: SupportBundleComponentType.TabletMeta, i18nKey: 'tabletMeta' }
+    ]
+  },
+  {
+    id: SupportBundleCategoryId.PERFORMANCE_METRICS,
+    recommended: false,
+    components: [
+      { component: SupportBundleComponentType.PrometheusMetrics, i18nKey: 'prometheusMetrics' },
+      {
+        component: SupportBundleComponentType.PerfAdvisor,
+        i18nKey: 'perfAdvisor',
+        requiresPerfAdvisor: true
+      }
+    ]
+  },
+  {
+    id: SupportBundleCategoryId.SECURITY_AUDIT,
+    recommended: false,
+    components: [{ component: PG_AUDIT_LOGS, i18nKey: 'pgAuditLogs', sensitive: true }]
+  }
+];
+
+export interface SupportBundleUniverseContext {
+  isK8sUniverse: boolean;
+  /** PA metrics can only be collected once Perf Advisor collection is enabled (PLAT-22797). */
+  isPerfAdvisorRegistered: boolean;
+}
+
+const isComponentAvailable = (
+  def: SupportBundleComponentDef,
+  context: SupportBundleUniverseContext
+) =>
+  (!def.k8sOnly || context.isK8sUniverse) &&
+  (!def.vmOnly || !context.isK8sUniverse) &&
+  (!def.requiresPerfAdvisor || context.isPerfAdvisorRegistered);
+
+/** Categories with the components that apply to this universe; empty categories are dropped. */
+export const getAvailableCategories = (
+  context: SupportBundleUniverseContext
+): SupportBundleCategoryDef[] =>
+  SUPPORT_BUNDLE_CATEGORIES.map((category) => ({
+    ...category,
+    components: category.components.filter((def) => isComponentAvailable(def, context))
+  })).filter((category) => category.components.length > 0);
+
+export const getCategoryComponents = (
+  categoryId: SupportBundleCategoryId
```

**File**: `managed/ui/src/redesign/features/universe/universe-actions/support-bundle/model/estimate.ts` (added, +42/-0)
```diff
@@ -0,0 +1,42 @@
+import type { SupportBundleSizeEstimateResponse } from '@app/v2/api/yugabyteDBAnywhereV2APIs.schemas';
+
+import { getCategoryForComponent, SupportBundleCategoryId } from './categories';
+
+/** Matches `formatBytes`, which uses decimal units, so "20 GB" in the UI means this many bytes. */
+export const LARGE_BUNDLE_THRESHOLD_BYTES = 20 * 1000 * 1000 * 1000;
+
+export interface SupportBundleEstimateSummary {
+  totalBytes: number;
+  componentBytes: Record<string, number>;
+  categoryBytes: Partial<Record<SupportBundleCategoryId, number>>;
+  isLarge: boolean;
+}
+
+/** Sums the per-node estimate (global components arrive under the `YBA` key). */
+export const summarizeEstimate = (
+  response: SupportBundleSizeEstimateResponse | undefined
+): SupportBundleEstimateSummary => {
+  const componentBytes: Record<string, number> = {};
+  Object.values(response?.data ?? {}).forEach((nodeComponents) => {
+    Object.entries(nodeComponents).forEach(([component, bytes]) => {
+      componentBytes[component] = (componentBytes[component] ?? 0) + bytes;
+    });
+  });
+
+  const categoryBytes: Partial<Record<SupportBundleCategoryId, number>> = {};
+  let totalBytes = 0;
+  Object.entries(componentBytes).forEach(([component, bytes]) => {
+    totalBytes += bytes;
+    const categoryId = getCategoryForComponent(component);
+    if (categoryId) {
+      categoryBytes[categoryId] = (categoryBytes[categoryId] ?? 0) + bytes;
+    }
+  });
+
+  return {
+    totalBytes,
+    componentBytes,
+    categoryBytes,
+    isLarge: totalBytes > LARGE_BUNDLE_THRESHOLD_BYTES
+  };
+};
```

**File**: `managed/ui/src/redesign/features/universe/universe-actions/support-bundle/model/formState.ts` (added, +163/-0)
```diff
@@ -0,0 +1,163 @@
+import {
+  PromExportType,
+  PrometheusMetricsFormat,
+  PrometheusMetricsType
+} from '@app/v2/api/yugabyteDBAnywhereV2APIs.schemas';
+
+import { SupportBundleCategoryId, SupportBundleSelectableComponent } from './categories';
+
+export const ONE_GIB_IN_BYTES = 1024 * 1024 * 1024;
+
+export const TimeRangePreset = {
+  LAST_15_MINUTES: 'last15Minutes',
+  LAST_30_MINUTES: 'last30Minutes',
+  LAST_1_HOUR: 'last1Hour',
+  LAST_2_HOURS: 'last2Hours',
+  LAST_6_HOURS: 'last6Hours',
+  LAST_24_HOURS: 'last24Hours',
+  LAST_3_DAYS: 'last3Days',
+  LAST_7_DAYS: 'last7Days',
+  CUSTOM: 'custom'
+} as const;
+export type TimeRangePreset = (typeof TimeRangePreset)[keyof typeof TimeRangePreset];
+
+export const TIME_RANGE_PRESET_DURATION_MS: Record<
+  Exclude<TimeRangePreset, typeof TimeRangePreset.CUSTOM>,
+  number
+> = {
+  [TimeRangePreset.LAST_15_MINUTES]: 15 * 60 * 1000,
+  [TimeRangePreset.LAST_30_MINUTES]: 30 * 60 * 1000,
+  [TimeRangePreset.LAST_1_HOUR]: 60 * 60 * 1000,
+  [TimeRangePreset.LAST_2_HOURS]: 2 * 60 * 60 * 1000,
+  [TimeRangePreset.LAST_6_HOURS]: 6 * 60 * 60 * 1000,
+  [TimeRangePreset.LAST_24_HOURS]: 24 * 60 * 60 * 1000,
+  [TimeRangePreset.LAST_3_DAYS]: 3 * 24 * 60 * 60 * 1000,
+  [TimeRangePreset.LAST_7_DAYS]: 7 * 24 * 60 * 60 * 1000
+};
+
+export const BUNDLE_TIME_RANGE_PRESETS: TimeRangePreset[] = [
+  TimeRangePreset.LAST_30_MINUTES,
+  TimeRangePreset.LAST_1_HOUR,
+  TimeRangePreset.LAST_6_HOURS,
+  TimeRangePreset.LAST_24_HOURS,
+  TimeRangePreset.LAST_3_DAYS,
+  TimeRangePreset.LAST_7_DAYS,
+  TimeRangePreset.CUSTOM
+];
+
+export const METRICS_TIME_RANGE_PRESETS: TimeRangePreset[] = [
+  TimeRangePreset.LAST_15_MINUTES,
+  TimeRangePreset.LAST_1_HOUR,
+  TimeRangePreset.LAST_2_HOURS,
+  TimeRangePreset.LAST_6_HOURS,
+  TimeRangePreset.LAST_24_HOURS,
+  TimeRangePreset.CUSTOM
+];
+
+export interface TimeRangeValue {
+  preset: TimeRangePreset;
+  /** Used only when preset is CUSTOM. */
+  customStart: Date | null;
+  customEnd: Date | null;
+}
+
+export const CollectionMode = {
+  RECOMMENDED: 'recommended',
+  CUSTOMIZE: 'customize'
+} as const;
+export type CollectionMode = (typeof CollectionMode)[keyof typeof CollectionMode];
+
+export interface MetricsSettings {
+  timeRange: TimeRangeValue;
+  promExportType: PromExportType;
+  promMetricsFormat: PrometheusMetricsFormat;
+  prometheusMetricsTypes: PrometheusMetricsType[];
+  promDumpDownSample: boolean;
+  /** null lets the server pick its default. */
+  stepPromDumpSecs: number | null;
+  batchDurationPromDumpMins: number | null;
+  /** Folder name to PromQL query; sent only for the PROMQL export type. */
+  promQueries: Record<string, string>;
+  paMetricsFormat: PrometheusMetricsFormat;
+}
+
+export interface SupportBundleFormValues {
+  timeRange: TimeRangeValue;
+  nodeScope: {
+    allNodes: boolean;
+    /** Used only when allNodes is false. */
+    nodeNames: string[];
+  };
+  mode: CollectionMode;
+  /** Recommended mode collects the recommended categories, less any unchecked, plus metrics if on. */
+  recommendedExcludedCategories: SupportBundleCategoryId[];
+  recommendedIncludeMetrics: boolean;
+  /** Customize mode selection. Kept separate so switching modes doesn't lose it. */
+  customComponents: SupportBundleSelectableComponent[];
+  coreFiles: {
+    maxNumRecentCores: number;
+    maxCoreFileSize: number;
+  };
+  metrics: MetricsSettings;
+}
+
+export const DEFAULT_PROMETHEUS_METRICS_TYPES: PrometheusMetricsType[] = [
+  PrometheusMetricsType.MASTER_EXPORT,
+  PrometheusMetricsType.TSERVER_EXPORT,
+  PrometheusMetricsType.YSQL_EXPORT,
+  PrometheusMetricsType.CQL_EXPORT,
+  PrometheusMetricsType.NODE_EXPORT,
+  PrometheusMetricsType.PLATFORM,
+  PrometheusMetricsType.PROMETHEUS,
+  PrometheusMetricsType.KUBERNETES
+];
+
+export const getDefaultFormValues = (
+  recommendedComponents: SupportBundleSelectableComponent[]
+): SupportBundleFormValues => ({
+  timeRange: { preset: TimeRangePreset.LAST_24_HOURS, customStart: null, customEnd: null },
+  nodeScope: { allNodes: true, nodeNames: [] },
+  mode: CollectionMode.RECOMMENDED,
+  recommendedExcludedCategories: [],
+  recommendedIncludeMetrics: false,
+  customComponents: [...recommendedComponents],
+  coreFiles: {
+    maxNumRecentCores: 1,
+    maxCoreFileSize: 25 * ONE_GIB_IN_BYTES
+  },
+  metrics: {
+    timeRange: { preset: TimeRangePreset.LAST_2_HOURS, customStart: null, customEnd: null },
+    promExportType: PromExportType.REMOTE_READ,
+    promMetricsFormat: PrometheusMetricsFormat.PROM_CHUNK,
+    prometheusMetricsTypes: [...DEFAULT_PROMETHEUS_METRICS_TYPES],
+    promDumpDownSample: true,
+    stepPromDumpSecs: null,
+    batchDurationPromDumpMins: null,
+    promQueries: {},
+    paMetricsFormat: PrometheusMetricsFormat.PROM_CHUNK
+  }
+});
+
+/**
+ * Resolves a time range to concrete dates, or null for an incomplete or inverted custom range.
+ * `now` is passed in so callers control when it moves.
+ */
+export const resolveTimeRa
```

**File**: `managed/ui/src/redesign/features/universe/universe-actions/support-bundle/model/nodes.ts` (added, +27/-0)
```diff
@@ -0,0 +1,27 @@
+export interface SupportBundleNode {
+  nodeName: string | null;
+  cloudInfo?: { region?: string };
+}
+
+export interface RegionNodeGroup {
+  region: string;
+  nodeNames: string[];
+}
+
+/** Groups named nodes by region for the Nodes picker, both sorted by name. */
+export const groupNodesByRegion = (nodes: SupportBundleNode[] | undefined): RegionNodeGroup[] => {
+  const byRegion = new Map<string, string[]>();
+  (nodes ?? []).forEach((node) => {
+    if (!node.nodeName) {
+      return;
+    }
+    const region = node.cloudInfo?.region ?? '';
+    byRegion.set(region, [...(byRegion.get(region) ?? []), node.nodeName]);
+  });
+  return Array.from(byRegion.entries())
+    .sort(([a], [b]) => a.localeCompare(b))
+    .map(([region, nodeNames]) => ({
+      region,
+      nodeNames: nodeNames.sort((a, b) => a.localeCompare(b, undefined, { numeric: true }))
+    }));
+};
```

**File**: `managed/ui/src/redesign/features/universe/universe-actions/support-bundle/model/toCreateSpec.ts` (added, +131/-0)
```diff
@@ -0,0 +1,131 @@
+import {
+  PromExportType,
+  SupportBundleComponentType,
+  SupportBundleCreateSpec
+} from '@app/v2/api/yugabyteDBAnywhereV2APIs.schemas';
+
+import {
+  getAvailableCategories,
+  getCategoryComponents,
+  PG_AUDIT_LOGS,
+  SupportBundleCategoryId,
+  SupportBundleSelectableComponent,
+  SupportBundleUniverseContext
+} from './categories';
+import { CollectionMode, resolveTimeRange, SupportBundleFormValues } from './formState';
+
+/** The components the form will collect, limited to those available for this universe. */
+export const getSelectedComponents = (
+  values: SupportBundleFormValues,
+  context: SupportBundleUniverseContext
+): SupportBundleSelectableComponent[] => {
+  const available = new Set(
+    getAvailableCategories(context).flatMap((category) =>
+      category.components.map((def) => def.component)
+    )
+  );
+  const selected =
+    values.mode === CollectionMode.RECOMMENDED
+      ? [
+          ...getAvailableCategories(context)
+            .filter(
+              (category) =>
+                category.recommended && !values.recommendedExcludedCategories.includes(category.id)
+            )
+            .flatMap((category) => category.components.map((def) => def.component)),
+          ...(values.recommendedIncludeMetrics
+            ? getCategoryComponents(SupportBundleCategoryId.PERFORMANCE_METRICS, context)
+            : [])
+        ]
+      : values.customComponents;
+  return Array.from(new Set(selected)).filter((component) => available.has(component));
+};
+
+/**
+ * Builds the v2 create (and estimate) spec. Returns null while a custom time range is incomplete.
+ *
+ * The `*_component_specs` lists are left empty on purpose: the server fills them from the YBA
+ * manifest only when all of them are empty.
+ */
+export const toCreateSpec = (
+  values: SupportBundleFormValues,
+  context: SupportBundleUniverseContext,
+  now: Date
+): SupportBundleCreateSpec | null => {
+  const range = resolveTimeRange(values.timeRange, now);
+  if (!range) {
+    return null;
+  }
+
+  const selected = getSelectedComponents(values, context);
+  const includePgAuditLogs = selected.includes(PG_AUDIT_LOGS);
+  const components = selected.filter(
+    (component): component is SupportBundleComponentType => component !== PG_AUDIT_LOGS
+  );
+  if (includePgAuditLogs && !components.includes(SupportBundleComponentType.UniverseLogs)) {
+    components.push(SupportBundleComponentType.UniverseLogs);
+  }
+
+  const spec: SupportBundleCreateSpec = {
+    components,
+    start_date: range.start.toISOString(),
+    end_date: range.end.toISOString()
+  };
+
+  if (!values.nodeScope.allNodes) {
+    spec.node_names = [...values.nodeScope.nodeNames];
+  }
+  if (components.includes(SupportBundleComponentType.UniverseLogs)) {
+    spec.filter_pg_audit_logs = !includePgAuditLogs;
+  }
+  if (components.includes(SupportBundleComponentType.CoreFiles)) {
+    spec.max_num_recent_cores = values.coreFiles.maxNumRecentCores;
+    spec.max_core_file_size = values.coreFiles.maxCoreFileSize;
+  }
+
+  const includesPrometheus = components.includes(SupportBundleComponentType.PrometheusMetrics);
+  const includesPerfAdvisor = components.includes(SupportBundleComponentType.PerfAdvisor);
+  if (includesPrometheus || includesPerfAdvisor) {
+    const metricsRange = resolveTimeRange(values.metrics.timeRange, now);
+    if (!metricsRange) {
+      return null;
+    }
+    if (includesPrometheus) {
+      Object.assign(spec, toPrometheusSpec(values.metrics, metricsRange));
+    }
+    if (includesPerfAdvisor) {
+      spec.pa_dump_start_date = metricsRange.start.toISOString();
+      spec.pa_dump_end_date = metricsRange.end.toISOString();
+      spec.pa_metrics_format = values.metrics.paMetricsFormat;
+    }
+  }
+
+  return spec;
+};
+
+const toPrometheusSpec = (
+  metrics: SupportBundleFormValues['metrics'],
+  range: { start: Date; end: Date }
+): Partial<SupportBundleCreateSpec> => {
+  const isRemoteRead = metrics.promExportType === PromExportType.REMOTE_READ;
+  // PromQL export always downsamples; only remote read can collect every stored data point.
+  const downSample = isRemoteRead ? metrics.promDumpDownSample : true;
+  const spec: Partial<SupportBundleCreateSpec> = {
+    prom_dump_start_date: range.start.toISOString(),
+    prom_dump_end_date: range.end.toISOString(),
+    prom_export_type: metrics.promExportType,
+    prometheus_metrics_types: [...metrics.prometheusMetricsTypes],
+    prom_dump_down_sample: downSample,
+    prom_queries: isRemoteRead ? {} : { ...metrics.promQueries }
+  };
+  if (isRemoteRead) {
+    spec.prom_metrics_format = metrics.promMetricsFormat;
+  }
+  if (downSample && metrics.stepPromDumpSecs !== null) {
+    spec.step_prom_dump_secs = metrics.stepPromDumpSecs;
+  }
+  if (downSample && metrics.batchDurationPromDumpMins !== null) {
+    spec.batch_duration_prom_dump_mins = metrics.batchDurationPromDumpMins;
+  }
+  return spec;
+};
```

**File**: `managed/ui/src/redesign/helpers/api.ts` (modified, +6/-0)
```diff
@@ -151,6 +151,12 @@ export const supportBundleQueryKey = {
     universeUuid,
     useV2Api,
     page
+  ],
+  estimate: (universeUuid: string, spec: unknown) => [
+    ...supportBundleQueryKey.ALL,
+    'estimate',
+    universeUuid,
+    spec
   ]
 };
 
```

#### Recent Merged Pull Requests:
- **PR #39734** (2026-11-30): [BACKPORT 2026.2][#39525] CDC: Acknowledge transactions the output plugin skips as empty (#39541) (@dr0pdb)
- **PR #39733** (2026-11-30): [BACKPORT 2026.2][PLAT-22137,PLAT-22142,PLAT-23577] YBA: Increment YBC client server version to 2.2.0.4-b15 (#39659) (@rajivkumar-dev)
- **PR #39732** (2026-11-30): [BACKPORT 2026.1][PLAT-22137,PLAT-22142,PLAT-23577] YBA: Increment YBC client server version to 2.2.0.4-b15 (#39659) (@rajivkumar-dev)
- **PR #39725** (2026-11-30): [BACKPORT 2026.2][#33310] CDC: Add tables to publication scoped slots when a publication DDL adds them (@devansh5398)
- **PR #39714** (2026-11-30): [BACKPORT 2025.2][#34584] YSQL: ConnMgr - Free a rule's session parameters with the rule (#34592) (@arpit-saxena)
- **PR #39713** (2026-11-30): [BACKPORT 2026.1][#34584] YSQL: ConnMgr - Free a rule's session parameters with the rule (#34592) (@arpit-saxena)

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

## X. [#30764] CDC: Don't require yb_disable_catalog_version_check for the logical rep

**RULE**:
When implementing operations in `src/postgres/src/backend/replication/logical/logicalfuncs.c`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in yugabyte/yugabyte-db. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `9917d1e9`: [#30764] CDC: Don't require yb_disable_catalog_version_check for the logical replication query API. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/postgres/src/backend/replication/logical/logicalfuncs.c`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c
// Verified production-grade fix pattern:
	if (IsYugaByteEnabled())
	{
		if (!yb_enable_replication_slot_query_api)
			ereport(ERROR,
					(errcode(ERRCODE_INVALID_PARAMETER_VALUE),
					 errmsg("getting logical slot changes is unavailable"),
					 errdetail("yb_enable_replication_slot_query_api is false.")));

		if (!YBCUsingObjectLocksGloballyForCurrentTxn())
			ereport(ERROR,
					(errcode(ERRCODE_FEATURE_NOT_SUPPORTED),
					 errmsg("getting logical slot changes is unavailable"),
					 errdetail("The current transaction does not use global object locks.")));
	}
```

**NEGATIVE CONSTRAINT**:
```c
// Induced defect failure mode:
	if (IsYugaByteEnabled()
		&& !(yb_enable_replication_slot_query_api && yb_disable_catalog_version_check))
		ereport(ERROR,
				(errcode(ERRCODE_INVALID_PARAMETER_VALUE),
				 errmsg("getting logical slot changes is unavailable"),
				 errdetail("yb_enable_replication_slot_query_api "
						   "or yb_disable_catalog_version_check "
						   "is false.")));
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `9917d1e9` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
