# Domain G — Architecture Intelligence: Architecture Intelligence: yugabyte-yugabyte-db-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "yugabyte-yugabyte-db-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T12:50:57.054Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-yugabyte-yugabyte-db-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [yugabyte-yugabyte-db-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T12:50:57.054Z`  
> **Learning ID**: `LEARN-EVO-yugabyte-yugabyte-db-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from yugabyte-yugabyte-db-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/yugabyte-yugabyte-db-learnings.md`  
> **Source**: github ([https://github.com/yugabyte/yugabyte-db](https://github.com/yugabyte/yugabyte-db))  
> **Source Version**: `0075e7df`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-16T12:50:47.621Z  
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
> **Harvest Timestamp**: 2026-12-16T12:50:47.615Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `yugabyte/yugabyte-db`
- **Description**: YugabyteDB - the cloud native distributed SQL database for mission-critical applications.
- **Primary Language / Ecosystem**: C
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 10697 stars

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
from ybops.node_agent.rpc import RpcClient, NODE_AGENT_AUTH_TOKEN_ENV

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
      The JWT to authenticate the client is read from the node_agent_auth_token env var.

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
        self.ssh_conn.upload_file_to_remote_server(local_path, remote_path
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #41091** (2026-12-16): **[PLAT-24365] YBA: Allow entering the GCS federated IAM audience directly**
  *Symptoms*: ## Summary  The GCS card under "Access to other clouds" only offered a credential configuration file upload, although the file is read in the browser solely to extract the audience and only the audience is sent to YBA (and is all the API requires). Unlike the S3 card, users who already had the audience (API-created or copied provider) had to re-download the file.  - Add an Audience input to the GCS card, prefilled from the saved provider; the file upload stays as an optional way to fill it in. - Validation now says "Audience is required." instead of asking for a file. - A bad or removed file no longer clobbers a typed audience; added a "Remove file" button.  UI only; the API payload is unchanged. Not changed (per ticket, needs a team decision): the browser-only `service_account_impersonation_url` check on uploaded files, and the placeholder setup-guide link.  ## Upgrade/Rollback safety  UI-only change, no API, schema or payload changes; safe to upgrade and roll back.  ## Test plan  - [x] `npx vitest run CrossCloudFederatedIamFields` (16 tests pass, including new typed-audience and required-audience cases) - [x] `prettier --check` on changed files 
  **Post-Mortem & Fix Analysis**:
  >   <!-- Reviewable:start --> This change is [<img src="https://reviewable.io/review_button.svg" height="34" align="absmiddle" alt="Reviewable"/>](https://reviewable.io/reviews/yugabyte/yugabyte-db/41091) <!-- Reviewable:end --> 
  > Closing: UI changes are handled by the UI team; PLAT-24365 is being reassigned.

- **Issue #41086** (2026-12-16): **[BACKPORT 2026.1][#40954] DocDB: yb_thin_client: stamp every continuation of a batch with the batch's read time (#40955)**
  *Symptoms*: Fixes #40954.  ## Bug  Take a `ybthin_read_async` read request (one RPC) with two read ops, A and B, each reading a key range. An op returns at most its row limit per reply; if rows remain, the reply carries a paging state that the caller sends back to read the rest. The request carries no read time, and both ops are served by the same tablet:  - The tserver picks no request-wide read time for a single-tablet request, so the tablet picks its own, say 100, and reads both ops at it. - A reads to the end of the tablet. Its paging state in the reply points at the next tablet and has **no** read time (`Tablet::CreatePagingStateForRead`). - B stops at its row limit inside the tablet. Its paging state in the reply has read time **100**.  Before returning the reply to the caller, `FinishRead` (in the thin client) adds a header to each op's paging state, holding the read time that op's next read must use. It took that time from the paging states it had processed *so far*. A was processed first, before any read time had been seen, so its header got **0**, and B's got **100**. The caller then sends both paging states back, in a new request, to read the rest of each op, and `ybthin_read_async` rejects it because the two headers have different read times:  ``` YBTHIN_INVALID: all continuation ops in a batch must share the paging session ```  Restarting the read sends the same ops to the same tablet, so it fails the same way every time.  This happens only when a request without a read time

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

### Incident Patch 1: `fdac1dd3` (2026-12-16)
**Commit Message**: [#35808] YSQL: Fix crash in CREATE INDEX with a whole-row reference in its predicate or expressions (#40262)

## Summary

Fixes #35808.

CREATE INDEX crashes the backend during the build scan when the index
predicate or an index expression references the whole row, for example
`CREATE INDEX ON t (k) WHERE t IS NOT NULL`. Debug builds fail
`Assert(attnum > 0)` in `ybcBuildScanPlanForIndexBuild`; release builds
read before the start of the tuple descriptor. The crash leaves the
index invalid.

The index-build column projection (95e47f1c055, on by default through
`yb_enable_index_backfill_scan_optimization`) turns every attno the
index's keys, expressions and predicate reference into a scan target,
and assumes each one is a user column. A whole-row reference is attno 0.
PostgreSQL allows it in index predicates and expressions, and
`DefineIndex` doesn't reject it. With the optimization off, the build
reads whole rows and isn't affected.

The fix maps attno 0 to a whole-row Var (varattno 0, the relation's row
type). `ybcBuildRequiredAttrs` already expands such a target to every
non-dropped column, as it does for a planner-built scan that selects the
whole row, so the build fetches the f

**File**: `src/postgres/src/backend/access/yb_scan/yb_scan_core.c` (modified, +38/-20)
```diff
@@ -4024,27 +4024,45 @@ ybcBuildScanPlanForIndexBuild(Relation relation, IndexInfo *indexInfo)
 		TargetEntry *tle;
 		Form_pg_attribute attr;
 
-		/*
-		 * Only non-system columns should be in required_attrs. ybctid is
-		 * handled separately above, and other system columns cannot be indexed.
-		 */
-		Assert(attnum > 0);
+		if (attnum == InvalidAttrNumber)
+		{
+			/*
+			 * A whole-row reference in the index expressions or predicate.
+			 * ybcBuildRequiredAttrs fetches every column for a varattno 0
+			 * target.
+			 */
+			var = makeVar(varno,
+						  InvalidAttrNumber,
+						  RelationGetForm(relation)->reltype,
+						  -1,		/* typmod */
+						  InvalidOid,	/* collation */
+						  0);		/* varlevelsup */
+		}
+		else
+		{
+			/*
+			 * Only non-system columns should be in required_attrs. ybctid is
+			 * handled separately above, and other system columns cannot be
+			 * indexed.
+			 */
+			Assert(attnum > 0);
 
-		/*
-		 * Verify the column exists and is not dropped. The parser should have
-		 * already rejected any attempt to create an index on a dropped or
-		 * non-existent column, so this is just a sanity check.
-		 */
-		Assert(attnum <= tupdesc->natts);
-		attr = TupleDescAttr(tupdesc, attnum - 1);
-		Assert(!attr->attisdropped);
-
-		var = makeVar(varno,
-					  attnum,
-					  attr->atttypid,
-					  attr->atttypmod,
-					  attr->attcollation,
-					  0);	/* varlevelsup */
+			/*
+			 * Verify the column exists and is not dropped. The parser should
+			 * have already rejected any attempt to create an index on a
+			 * dropped or non-existent column, so this is just a sanity check.
+			 */
+			Assert(attnum <= tupdesc->natts);
+			attr = TupleDescAttr(tupdesc, attnum - 1);
+			Assert(!attr->attisdropped);
+
+			var = makeVar(varno,
+						  attnum,
+						  attr->atttypid,
+						  attr->atttypmod,
+						  attr->attcollation,
+						  0);	/* varlevelsup */
+		}
 
 		tle = makeTargetEntry((Expr *) var,
 							  resno++,
```

**File**: `src/postgres/src/test/regress/expected/yb.orig.alter_table_typmod_index.out` (modified, +17/-2)
```diff
@@ -320,12 +320,15 @@ TRUNCATE typmod_idx_info;
 DROP TABLE guc_test;
 -- Only indexes that reference the altered column, including through INCLUDE, are checked.
 -- Reuse is turned off to show which.
--- Indexes with whole-row references cannot be built yet (#35808).
 CREATE TABLE dep_test (k int PRIMARY KEY, a varchar(10), b varchar(10));
 CREATE INDEX NONCONCURRENTLY idx_dep_expr_a ON dep_test (lower(a));
 CREATE INDEX NONCONCURRENTLY idx_dep_part_a ON dep_test (k) WHERE a <> '';
 CREATE INDEX NONCONCURRENTLY idx_dep_expr_incl_b ON dep_test (lower(a)) INCLUDE (b);
 CREATE INDEX NONCONCURRENTLY idx_dep_part_incl_b ON dep_test (k) INCLUDE (b) WHERE a <> '';
+-- A whole-row reference depends on no single column, so a typmod change to any
+-- column doesn't rebuild these.
+CREATE INDEX NONCONCURRENTLY idx_dep_row_expr ON dep_test ((dep_test IS NOT NULL));
+CREATE INDEX NONCONCURRENTLY idx_dep_row_part ON dep_test (k) WHERE dep_test IS NOT NULL;
 -- expressions are not allowed in INCLUDE.
 CREATE INDEX NONCONCURRENTLY idx_dep_incl_expr ON dep_test (k) INCLUDE (lower(b));
 ERROR:  expressions are not supported in included columns
@@ -336,34 +339,46 @@ CALL typmod_idx_snapshot('alter b, reuse off', 'idx_dep_expr_a');
 CALL typmod_idx_snapshot('alter b, reuse off', 'idx_dep_part_a');
 CALL typmod_idx_snapshot('alter b, reuse off', 'idx_dep_expr_incl_b');
 CALL typmod_idx_snapshot('alter b, reuse off', 'idx_dep_part_incl_b');
+CALL typmod_idx_snapshot('alter b, reuse off', 'idx_dep_row_expr');
+CALL typmod_idx_snapshot('alter b, reuse off', 'idx_dep_row_part');
 SET yb_alter_type_reuse_expr_and_partial_indexes = off;
 ALTER TABLE dep_test ALTER COLUMN b TYPE varchar(20);
 RESET yb_alter_type_reuse_expr_and_partial_indexes;
 CALL typmod_idx_record('alter b, reuse off', 'idx_dep_expr_a');
 CALL typmod_idx_record('alter b, reuse off', 'idx_dep_part_a');
 CALL typmod_idx_record('alter b, reuse off', 'idx_dep_expr_incl_b');
 CALL typmod_idx_record('alter b, reuse off', 'idx_dep_part_incl_b');
+CALL typmod_idx_record('alter b, reuse off', 'idx_dep_row_expr');
+CALL typmod_idx_record('alter b, reuse off', 'idx_dep_row_part');
 CALL typmod_idx_snapshot('alter b, reuse on', 'idx_dep_expr_a');
 CALL typmod_idx_snapshot('alter b, reuse on', 'idx_dep_part_a');
 CALL typmod_idx_snapshot('alter b, reuse on', 'idx_dep_expr_incl_b');
 CALL typmod_idx_snapshot('alter b, reuse on', 'idx_dep_part_incl_b');
+CALL typmod_idx_snapshot('alter b, reuse on', 'idx_dep_row_expr');
+CALL typmod_idx_snapshot('alter b, reuse on', 'idx_dep_row_part');
 ALTER TABLE dep_test ALTER COLUMN b TYPE varchar(30);
 CALL typmod_idx_record('alter b, reuse on', 'idx_dep_expr_a');
 CALL typmod_idx_record('alter b, reuse on', 'idx_dep_part_a');
 CALL typmod_idx_record('alter b, reuse on', 'idx_dep_expr_incl_b');
 CALL typmod_idx_record('alter b, reuse on', 'idx_dep_part_incl_b');
+CALL typmod_idx_record('alter b, reuse on', 'idx_dep_row_expr');
+CALL typmod_idx_record('alter b, reuse on', 'idx_dep_row_part');
 SELECT * FROM typmod_idx_results ORDER BY description, relname;
     description     |       relname       |   oid   | relfilenode 
 --------------------+---------------------+---------+-------------
  alter b, reuse off | idx_dep_expr_a      | reused  | reused
  alter b, reuse off | idx_dep_expr_incl_b | changed | changed
  alter b, reuse off | idx_dep_part_a      | reused  | reused
  alter b, reuse off | idx_dep_part_incl_b | changed | changed
+ alter b, reuse off | idx_dep_row_expr    | reused  | reused
+ alter b, reuse off | idx_dep_row_part    | reused  | reused
  alter b, reuse on  | idx_dep_expr_a      | reused  | reused
  alter b, reuse on  | idx_dep_expr_incl_b | reused  | reused
  alter b, reuse on  | idx_dep_part_a      | reused  | reused
  alter b, reuse on  | idx_dep_part_incl_b | reused  | reused
-(8 rows)
+ alter b, reuse on  | idx_dep_row_expr    | reused  | reused
+ alter b, reuse on  | idx_dep_row_part    | reused  | reused
+(12 rows)
 
 SELECT k, b FROM dep_test WHERE lower(a) = 'abc';
  k |  b  
```

**File**: `src/postgres/src/test/regress/expected/yb.orig.create_index.out` (modified, +99/-0)
```diff
@@ -1799,3 +1799,102 @@ Index "public.Test_"_index_WITH_""_different'_'quotes' and spaces"
  col2   | integer | yes  | col2
 lsm, for table "public.Test Table"
 
+-- Index builds with a whole-row reference in the predicate or expressions
+-- (#35808). The dropped column must not be read.
+CREATE TABLE wholerow_tbl (k int PRIMARY KEY, v text, d int);
+ALTER TABLE wholerow_tbl DROP COLUMN d;
+INSERT INTO wholerow_tbl VALUES (1, 'a'), (2, NULL);
+CREATE INDEX wholerow_pred_idx ON wholerow_tbl (k) WHERE wholerow_tbl IS NOT NULL;
+CREATE INDEX wholerow_expr_idx ON wholerow_tbl ((wholerow_tbl IS NOT NULL));
+CREATE INDEX NONCONCURRENTLY wholerow_pred_nc_idx ON wholerow_tbl (v)
+    WHERE wholerow_tbl IS NOT NULL;
+-- The build pushes k > 0 down to DocDB as a scan filter and evaluates the
+-- whole predicate in the backend, which has to leave out k = 2.
+CREATE INDEX wholerow_mixed_idx ON wholerow_tbl (k)
+    WHERE k > 0 AND wholerow_tbl IS NOT NULL;
+SELECT indexrelid::regclass, indisvalid FROM pg_index
+    WHERE indrelid = 'wholerow_tbl'::regclass ORDER BY 1;
+      indexrelid      | indisvalid 
+----------------------+------------
+ wholerow_tbl_pkey    | t
+ wholerow_pred_idx    | t
+ wholerow_expr_idx    | t
+ wholerow_pred_nc_idx | t
+ wholerow_mixed_idx   | t
+(5 rows)
+
+-- Rows inserted after the build.
+INSERT INTO wholerow_tbl VALUES (3, 'c'), (4, NULL);
+SELECT yb_index_check('wholerow_pred_idx'::regclass);
+ yb_index_check 
+----------------
+(0 rows)
+
+SELECT yb_index_check('wholerow_expr_idx'::regclass);
+ yb_index_check 
+----------------
+(0 rows)
+
+SELECT yb_index_check('wholerow_pred_nc_idx'::regclass);
+ yb_index_check 
+----------------
+(0 rows)
+
+SELECT yb_index_check('wholerow_mixed_idx'::regclass);
+ yb_index_check 
+----------------
+(0 rows)
+
+EXPLAIN (COSTS OFF) /*+ IndexScan(wholerow_tbl wholerow_pred_idx) */
+SELECT k FROM wholerow_tbl WHERE wholerow_tbl IS NOT NULL ORDER BY k;
+                        QUERY PLAN                        
+----------------------------------------------------------
+ Sort
+   Sort Key: k
+   ->  Index Scan using wholerow_pred_idx on wholerow_tbl
+(3 rows)
+
+/*+ IndexScan(wholerow_tbl wholerow_pred_idx) */
+SELECT k FROM wholerow_tbl WHERE wholerow_tbl IS NOT NULL ORDER BY k;
+ k 
+---
+ 1
+ 3
+(2 rows)
+
+EXPLAIN (COSTS OFF) /*+ IndexScan(wholerow_tbl wholerow_expr_idx) */
+SELECT k FROM wholerow_tbl WHERE (wholerow_tbl IS NOT NULL) = false ORDER BY k;
+                         QUERY PLAN                         
+------------------------------------------------------------
+ Sort
+   Sort Key: k
+   ->  Index Scan using wholerow_expr_idx on wholerow_tbl
+         Index Cond: ((wholerow_tbl.* IS NOT NULL) = false)
+(4 rows)
+
+/*+ IndexScan(wholerow_tbl wholerow_expr_idx) */
+SELECT k FROM wholerow_tbl WHERE (wholerow_tbl IS NOT NULL) = false ORDER BY k;
+ k 
+---
+ 2
+ 4
+(2 rows)
+
+EXPLAIN (COSTS OFF) /*+ IndexScan(wholerow_tbl wholerow_pred_nc_idx) */
+SELECT k, v FROM wholerow_tbl WHERE wholerow_tbl IS NOT NULL ORDER BY v;
+                         QUERY PLAN                          
+-------------------------------------------------------------
+ Sort
+   Sort Key: v
+   ->  Index Scan using wholerow_pred_nc_idx on wholerow_tbl
+(3 rows)
+
+/*+ IndexScan(wholerow_tbl wholerow_pred_nc_idx) */
+SELECT k, v FROM wholerow_tbl WHERE wholerow_tbl IS NOT NULL ORDER BY v;
+ k | v 
+---+---
+ 1 | a
+ 3 | c
+(2 rows)
+
+DROP TABLE wholerow_tbl;
```

**File**: `src/postgres/src/test/regress/sql/yb.orig.alter_table_typmod_index.sql` (modified, +12/-1)
```diff
@@ -228,35 +228,46 @@ DROP TABLE guc_test;
 
 -- Only indexes that reference the altered column, including through INCLUDE, are checked.
 -- Reuse is turned off to show which.
--- Indexes with whole-row references cannot be built yet (#35808).
 CREATE TABLE dep_test (k int PRIMARY KEY, a varchar(10), b varchar(10));
 CREATE INDEX NONCONCURRENTLY idx_dep_expr_a ON dep_test (lower(a));
 CREATE INDEX NONCONCURRENTLY idx_dep_part_a ON dep_test (k) WHERE a <> '';
 CREATE INDEX NONCONCURRENTLY idx_dep_expr_incl_b ON dep_test (lower(a)) INCLUDE (b);
 CREATE INDEX NONCONCURRENTLY idx_dep_part_incl_b ON dep_test (k) INCLUDE (b) WHERE a <> '';
+-- A whole-row reference depends on no single column, so a typmod change to any
+-- column doesn't rebuild these.
+CREATE INDEX NONCONCURRENTLY idx_dep_row_expr ON dep_test ((dep_test IS NOT NULL));
+CREATE INDEX NONCONCURRENTLY idx_dep_row_part ON dep_test (k) WHERE dep_test IS NOT NULL;
 -- expressions are not allowed in INCLUDE.
 CREATE INDEX NONCONCURRENTLY idx_dep_incl_expr ON dep_test (k) INCLUDE (lower(b));
 INSERT INTO dep_test VALUES (1, 'Abc', 'Def');
 CALL typmod_idx_snapshot('alter b, reuse off', 'idx_dep_expr_a');
 CALL typmod_idx_snapshot('alter b, reuse off', 'idx_dep_part_a');
 CALL typmod_idx_snapshot('alter b, reuse off', 'idx_dep_expr_incl_b');
 CALL typmod_idx_snapshot('alter b, reuse off', 'idx_dep_part_incl_b');
+CALL typmod_idx_snapshot('alter b, reuse off', 'idx_dep_row_expr');
+CALL typmod_idx_snapshot('alter b, reuse off', 'idx_dep_row_part');
 SET yb_alter_type_reuse_expr_and_partial_indexes = off;
 ALTER TABLE dep_test ALTER COLUMN b TYPE varchar(20);
 RESET yb_alter_type_reuse_expr_and_partial_indexes;
 CALL typmod_idx_record('alter b, reuse off', 'idx_dep_expr_a');
 CALL typmod_idx_record('alter b, reuse off', 'idx_dep_part_a');
 CALL typmod_idx_record('alter b, reuse off', 'idx_dep_expr_incl_b');
 CALL typmod_idx_record('alter b, reuse off', 'idx_dep_part_incl_b');
+CALL typmod_idx_record('alter b, reuse off', 'idx_dep_row_expr');
+CALL typmod_idx_record('alter b, reuse off', 'idx_dep_row_part');
 CALL typmod_idx_snapshot('alter b, reuse on', 'idx_dep_expr_a');
 CALL typmod_idx_snapshot('alter b, reuse on', 'idx_dep_part_a');
 CALL typmod_idx_snapshot('alter b, reuse on', 'idx_dep_expr_incl_b');
 CALL typmod_idx_snapshot('alter b, reuse on', 'idx_dep_part_incl_b');
+CALL typmod_idx_snapshot('alter b, reuse on', 'idx_dep_row_expr');
+CALL typmod_idx_snapshot('alter b, reuse on', 'idx_dep_row_part');
 ALTER TABLE dep_test ALTER COLUMN b TYPE varchar(30);
 CALL typmod_idx_record('alter b, reuse on', 'idx_dep_expr_a');
 CALL typmod_idx_record('alter b, reuse on', 'idx_dep_part_a');
 CALL typmod_idx_record('alter b, reuse on', 'idx_dep_expr_incl_b');
 CALL typmod_idx_record('alter b, reuse on', 'idx_dep_part_incl_b');
+CALL typmod_idx_record('alter b, reuse on', 'idx_dep_row_expr');
+CALL typmod_idx_record('alter b, reuse on', 'idx_dep_row_part');
 SELECT * FROM typmod_idx_results ORDER BY description, relname;
 SELECT k, b FROM dep_test WHERE lower(a) = 'abc';
 TRUNCATE typmod_idx_info;
```

**File**: `src/postgres/src/test/regress/sql/yb.orig.create_index.sql` (modified, +35/-0)
```diff
@@ -537,3 +537,38 @@ CREATE INDEX "Test_""_index_WITH_""""_different'_'quotes' and spaces" ON "Test T
 \d "Test Index """
 \d "Test ""Index"""
 \d "Test_""_index_WITH_""""_different'_'quotes' and spaces"
+
+-- Index builds with a whole-row reference in the predicate or expressions
+-- (#35808). The dropped column must not be read.
+CREATE TABLE wholerow_tbl (k int PRIMARY KEY, v text, d int);
+ALTER TABLE wholerow_tbl DROP COLUMN d;
+INSERT INTO wholerow_tbl VALUES (1, 'a'), (2, NULL);
+CREATE INDEX wholerow_pred_idx ON wholerow_tbl (k) WHERE wholerow_tbl IS NOT NULL;
+CREATE INDEX wholerow_expr_idx ON wholerow_tbl ((wholerow_tbl IS NOT NULL));
+CREATE INDEX NONCONCURRENTLY wholerow_pred_nc_idx ON wholerow_tbl (v)
+    WHERE wholerow_tbl IS NOT NULL;
+-- The build pushes k > 0 down to DocDB as a scan filter and evaluates the
+-- whole predicate in the backend, which has to leave out k = 2.
+CREATE INDEX wholerow_mixed_idx ON wholerow_tbl (k)
+    WHERE k > 0 AND wholerow_tbl IS NOT NULL;
+SELECT indexrelid::regclass, indisvalid FROM pg_index
+    WHERE indrelid = 'wholerow_tbl'::regclass ORDER BY 1;
+-- Rows inserted after the build.
+INSERT INTO wholerow_tbl VALUES (3, 'c'), (4, NULL);
+SELECT yb_index_check('wholerow_pred_idx'::regclass);
+SELECT yb_index_check('wholerow_expr_idx'::regclass);
+SELECT yb_index_check('wholerow_pred_nc_idx'::regclass);
+SELECT yb_index_check('wholerow_mixed_idx'::regclass);
+EXPLAIN (COSTS OFF) /*+ IndexScan(wholerow_tbl wholerow_pred_idx) */
+SELECT k FROM wholerow_tbl WHERE wholerow_tbl IS NOT NULL ORDER BY k;
+/*+ IndexScan(wholerow_tbl wholerow_pred_idx) */
+SELECT k FROM wholerow_tbl WHERE wholerow_tbl IS NOT NULL ORDER BY k;
+EXPLAIN (COSTS OFF) /*+ IndexScan(wholerow_tbl wholerow_expr_idx) */
+SELECT k FROM wholerow_tbl WHERE (wholerow_tbl IS NOT NULL) = false ORDER BY k;
+/*+ IndexScan(wholerow_tbl wholerow_expr_idx) */
+SELECT k FROM wholerow_tbl WHERE (wholerow_tbl IS NOT NULL) = false ORDER BY k;
+EXPLAIN (COSTS OFF) /*+ IndexScan(wholerow_tbl wholerow_pred_nc_idx) */
+SELECT k, v FROM wholerow_tbl WHERE wholerow_tbl IS NOT NULL ORDER BY v;
+/*+ IndexScan(wholerow_tbl wholerow_pred_nc_idx) */
+SELECT k, v FROM wholerow_tbl WHERE wholerow_tbl IS NOT NULL ORDER BY v;
+DROP TABLE wholerow_tbl;
```

---

### Incident Patch 2: `c38bf65f` (2026-12-16)
**Commit Message**: [#40470] DocDB: Enter the quiescent mode only once every peer fsynced the last op (#40846)

## Summary

Fixes #40470.

A replica could enter the quiescent mode, and delete its WAL segments, once every peer had received its last op L.
With `durable_wal_write=false` the leader could still lose L in a power loss.
On restart the old leader lacked L, the quiescent follower won the election, and with 2 voters its NoOp could never commit: the leader could neither evict the stale peer nor add another, and the tablet stayed unavailable until `unsafe_config_change`.

Now a replica enters the mode only once every peer, the leader included, fsynced L:
- Each follower reports its last fsynced op in the new `ConsensusStatusPB.last_durable`.
  The leader keeps it per peer, counting it only when the peer's log is a prefix of its own.
- The leader sends the minimum over the peers and its own log in the new `ConsensusRequestPB.all_durable_op_id`, an op id rather than an index, since only a committed index identifies an op.
  `all_replicated_op_id` is no longer sent.
- An idle leader never fsynced its WAL tail, so leaders now start the overdue background fsync (`enable_wal_sync_on_consensus_update`) 

**File**: `architecture/design/docdb-quiescent-tablets.md` (modified, +3/-4)
```diff
@@ -56,14 +56,14 @@ The file is `quiescent_marker` in the WAL directory, next to the bootstrap state
 
 ## Entering the mode
 
-A replica enters the mode after nothing was appended to its log for `quiescent_tablet_idle_sec` (default 86400, 24 hours). `TSTabletManager` keeps a priority queue of tablets ordered by when each could enter the mode: its last append time plus the idle period. A background task wakes for the earliest one, and at least once a minute, or once per idle period if that is shorter, to pick up new tablets and `quiescent_tablet_idle_sec` raised from 0. It starts only after the tserver has processed a master heartbeat response: until then xCluster reports no WAL retention, so a producer tablet could delete WAL that its consumer still needs. Queued check times are not recomputed when a flag changes, so lowering `quiescent_tablet_idle_sec` or enabling `enable_quiescent_tablets` reaches an existing tablet at its next queued check, up to one old idle period later. It calls `TabletPeer::MaybeEnterQuiescentMode` for each due tablet, which tries to enter and returns the tablet's next check time. A failed attempt is retried after another idle period.
+A replica enters the mode after nothing was appended to its log for `quiescent_tablet_idle_sec` (default 86400, 24 hours). `TSTabletManager` keeps a priority queue of tablets ordered by when each could enter the mode: its last append time plus the idle period. A background task wakes for the earliest one, and at least once a minute, or once per idle period if that is shorter, to pick up new tablets and `quiescent_tablet_idle_sec` raised from 0. It starts only after the tserver has processed a master heartbeat response: until then xCluster reports no WAL retention, so a producer tablet could delete WAL that its consumer still needs. Queued check times are not recomputed when a flag changes, so lowering `quiescent_tablet_idle_sec` or enabling `enable_quiescent_tablets` reaches an existing tablet at its next queued check, up to one old idle period later. It calls `TabletPeer::MaybeEnterQuiescentMode` for each due tablet, which tries to enter and returns the tablet's next check time. A failed attempt is retried after another idle period, except a failed precondition 4, which is retried after at most 5 seconds: the replica asks its own log to sync L, and peers report their fsyncs within a few heartbeats. An idle log is synced only on request, for example after bootstrap replayed it. Leaders, like followers, start a background fsync of an overdue WAL with each request they prepare (`enable_wal_sync_on_consensus_update`).
 
 **Preconditions**, all checked on the replica in `TabletPeer::EnterQuiescentMode`:
 
 1. The tablet is neither the sys catalog nor a transaction status tablet (see [Scope](#scope-and-open-questions)).
 2. Committed op id and last received op id are both L, and no operations are pending. An operation stays in the operation tracker until it is applied, so this also means L was applied.
 3. No Raft config change is pending.
-4. Every peer has L. The leader tracks this as `all_replicated_op_id` in `PeerMessageQueue` and, while the AutoFlag is on, sends it in `ConsensusRequestPB.all_replicated_op_id`. A peer behind L could otherwise only catch up through remote bootstrap. So a peer that stays down keeps the tablet out of the mode until it is removed from the config, after `follower_unavailable_considered_failed_sec`.
+4. Every peer, the leader included, fsynced L. A peer behind L could otherwise only catch up through remote bootstrap, and with 2 voters not even that: the leader cannot commit the NoOp of its term, so it can neither evict the peer nor add another (#40470). Having received L is not enough, since with `durable_wal_write=false` a peer acks L before fsync and loses it in a power loss. While the AutoFlag is on, each follower reports its last fsynced op in `ConsensusStatusPB.last_durable`. The leader counts it only when the peer's log is a prefix of its own, and sends the minimum over the peers and its own log in `ConsensusRequestPB.all_durable_op_id`. Since L is committed, that op covers L when it is not earlier than L in term or index. `all_replicated_op_id` is no longer sent. A peer that stays down keeps the tablet out of the mode until it is removed from the config, after `follower_unavailable_considered_failed_sec`.
 5. The transaction participant has loaded the transactions from the intents DB after start, and has none, including applied ones still waiting for intent cleanup.
 6. No CDC or xCluster streams on the tablet: the xCluster and CDC retention index (`Log::GetXReplMinReplicatedIndex`) is unset, and there is no table-level WAL retention (`wal_retention_secs`, which CDC stream setup sets).
 7. No log anchors: remote bootstrap sessions and split parents anchor the segments.
@@ -106,7 +106,7 @@ If the WAL directory has a marker, bootstrap treats the tablet as existing even
 
 ## Running with no segments
 
-`Log::Init` loads
```

**File**: `src/yb/consensus/consensus.proto` (modified, +11/-2)
```diff
@@ -215,6 +215,10 @@ message ConsensusStatusPB {
   // The last operation applied by the peer.
   optional OpIdPB last_applied = 5;
 
+  // The last operation that the peer fsynced, with all operations before it in its log. Set while
+  // quiescent tablets are enabled.
+  optional OpIdPB last_durable = 6;
+
   // When the last request failed for some consensus related (internal) reason.
   // In some cases the error will have a specific code that the caller will
   // have to handle in certain ways.
@@ -358,8 +362,13 @@ message ConsensusRequestPB {
   // If enabled, a trace will be collected for this RPC and returned in the response.
   optional bool trace_requested = 12;
 
-  // The last op replicated to all peers tracked by the leader.
-  optional OpIdPB all_replicated_op_id = 13;
+  // No longer sent: a peer that received an op can still lose it in a power loss. Followers of an
+  // older leader that sends it do not enter the quiescent mode.
+  reserved 13;
+  reserved "all_replicated_op_id";
+
+  // The leader and all peers it tracks fsynced this operation, with all operations before it.
+  optional OpIdPB all_durable_op_id = 14;
 }
 
 message ConsensusResponsePB {
```

**File**: `src/yb/consensus/consensus_queue.cc` (modified, +36/-4)
```diff
@@ -45,6 +45,7 @@
 #include "yb/common/tablespace_parser.h"
 #include "yb/consensus/consensus.messages.h"
 #include "yb/consensus/consensus_context.h"
+#include "yb/consensus/log.h"
 #include "yb/consensus/log_util.h"
 #include "yb/consensus/opid_util.h"
 #include "yb/consensus/quorum_util.h"
@@ -80,6 +81,7 @@ DECLARE_uint64(rpc_max_message_size);
 
 DECLARE_uint64(consensus_max_batch_size_bytes);
 DECLARE_bool(enable_quiescent_tablets);
+DECLARE_bool(enable_wal_sync_on_consensus_update);
 DECLARE_int32(raft_heartbeat_interval_ms);
 DECLARE_double(leader_failure_max_missed_heartbeat_periods);
 
@@ -226,6 +228,7 @@ PeerMessageQueue::PeerMessageQueue(const scoped_refptr<MetricEntity>& metric_ent
       local_peer_uuid_(local_peer_pb_.has_permanent_uuid() ? local_peer_pb_.permanent_uuid()
                                                            : string()),
       tablet_id_(tablet_id),
+      log_(log),
       log_cache_(metric_entity, log, server_tracker, local_peer_pb.permanent_uuid(), tablet_id),
       operations_mem_tracker_(
           MemTracker::FindOrCreateTracker("OperationsFromDisk", parent_tracker)),
@@ -517,6 +520,12 @@ Status PeerMessageQueue::RequestForPeer(const string& uuid,
     propagated_safe_time = VERIFY_RESULT(context_->PreparePeerRequest());
   }
 
+  // Followers do the same on each request they get. Without it the last ops of an idle leader stay
+  // unsynced until the next append.
+  if (FLAGS_enable_wal_sync_on_consensus_update) {
+    log_->MaybeSyncInBackground();
+  }
+
   int64 current_term;
   RaftConfigPB active_config;
   {
@@ -600,7 +609,7 @@ Status PeerMessageQueue::RequestForPeer(const string& uuid,
 
     request->set_caller_term(queue_state_.current_term);
     if (FLAGS_enable_quiescent_tablets) {
-      queue_state_.all_replicated_op_id.ToPB(request->mutable_all_replicated_op_id());
+      CalcAllDurableOpIdOnLeaderUnlocked().ToPB(request->mutable_all_durable_op_id());
     }
     unreachable_time =
         MonoTime::Now().GetDeltaSince(peer->last_successful_communication_time);
@@ -1666,6 +1675,9 @@ bool PeerMessageQueue::ResponseFromPeer(const std::string& peer_uuid,
       // log, which is guaranteed by the Raft protocol to be a valid op.
 
       bool peer_has_prefix_of_log = IsOpInLog(OpId::FromPB(status.last_received()));
+      // The peer's durable op is in its log, so in ours too when the peer has a prefix of our log.
+      peer->last_durable = peer_has_prefix_of_log && status.has_last_durable()
+          ? OpId::FromPB(status.last_durable()) : OpId::Min();
       if (peer_has_prefix_of_log) {
         // If the latest thing in their log is in our log, we are in sync.
         peer->last_received = OpId::FromPB(status.last_received());
@@ -1803,9 +1815,29 @@ OpId PeerMessageQueue::TEST_GetAllReplicatedIndex() const {
   return queue_state_.all_replicated_op_id;
 }
 
-OpId PeerMessageQueue::GetAllReplicatedOpId() const {
-  LockGuard lock(queue_lock_);
-  return queue_state_.mode == Mode::LEADER ? queue_state_.all_replicated_op_id : OpId::Min();
+OpId PeerMessageQueue::GetAllDurableOpId() const {
+  {
+    LockGuard lock(queue_lock_);
+    if (queue_state_.mode == Mode::LEADER) {
+      return CalcAllDurableOpIdOnLeaderUnlocked();
+    }
+  }
+  return all_durable_op_id_from_leader_.load(std::memory_order_acquire);
+}
+
+void PeerMessageQueue::SetAllDurableOpIdFromLeader(const OpId& op_id) {
+  all_durable_op_id_from_leader_.store(op_id, std::memory_order_release);
+}
+
+OpId PeerMessageQueue::CalcAllDurableOpIdOnLeaderUnlocked() const {
+  // All these ops are in our log, where ordering by op id matches ordering by index.
+  auto result = log_->GetLatestDurableOpId();
+  for (const auto& [uuid, peer] : peers_map_) {
+    if (peer != local_peer_) {
+      result = std::min(result, peer->last_durable);
+    }
+  }
+  return result;
 }
 
 OpId PeerMessageQueue::GetAllAppliedOpId() const {
```

**File**: `src/yb/consensus/consensus_queue.h` (modified, +16/-2)
```diff
@@ -32,6 +32,7 @@
 
 #pragma once
 
+#include <atomic>
 #include <iosfwd>
 #include <string>
 #include <unordered_map>
@@ -179,6 +180,9 @@ class PeerMessageQueue {
     // The ID of the operation last applied by this peer.
     OpId last_applied;
 
+    // The last operation that the peer fsynced, if it is in the leader's log.
+    OpId last_durable;
+
     // Whether the last exchange with this peer was successful.
     bool is_last_exchange_successful = false;
 
@@ -374,8 +378,11 @@ class PeerMessageQueue {
 
   OpId TEST_GetCommittedIndex() const;
 
-  // Returns the last op replicated to all tracked peers, or OpId::Min() if not in leader mode.
-  OpId GetAllReplicatedOpId() const;
+  // Returns the last operation that all peers, the leader included, fsynced. Outside of leader
+  // mode returns the value most recently sent by a leader.
+  OpId GetAllDurableOpId() const;
+
+  void SetAllDurableOpIdFromLeader(const OpId& op_id);
 
   OpId GetAllAppliedOpId() const;
 
@@ -620,6 +627,8 @@ class PeerMessageQueue {
   // Updates op id replicated on each node.
   void UpdateAllReplicatedOpId(OpId* result) REQUIRES(queue_lock_);
 
+  OpId CalcAllDurableOpIdOnLeaderUnlocked() const REQUIRES(queue_lock_);
+
   // Updates op ID applied on each node.
   void UpdateAllAppliedOpId(OpId* result) REQUIRES(queue_lock_);
 
@@ -686,6 +695,11 @@ class PeerMessageQueue {
   // adds some extra assurance that this implementation property doesn't change.
   DFAKE_MUTEX(append_fake_lock_);
 
+  const scoped_refptr<log::Log> log_;
+
+  // A value from an earlier leader stays true: an op that every peer fsynced is never overwritten.
+  std::atomic<OpId> all_durable_op_id_from_leader_{OpId()};
+
   LogCache log_cache_;
 
   std::shared_ptr<MemTracker> operations_mem_tracker_;
```

**File**: `src/yb/consensus/log.cc` (modified, +5/-0)
```diff
@@ -1849,6 +1849,10 @@ OpId Log::GetLatestEntryOpId() const {
   return last_synced_entry_op_id_.load(boost::memory_order_acquire);
 }
 
+OpId Log::GetLatestDurableOpId() const {
+  return last_durable_entry_op_id_.load(std::memory_order_acquire);
+}
+
 WalEntryState Log::WalState(const OpId& op_id) {
   if (op_id > GetLatestEntryOpId()) {
     // Still queued, a fsync now would not cover it.
@@ -2421,6 +2425,7 @@ Status Log::LoadQuiescentMarker(const std::vector<std::string>& wal_dir_files) {
   quiescent_marker_op_id_.store(op_id, boost::memory_order_release);
   last_appended_entry_op_id_ = op_id;
   last_synced_entry_op_id_.store(op_id, boost::memory_order_release);
+  last_durable_entry_op_id_.store(op_id, std::memory_order_release);
   last_appended_entry_hybrid_time_ = HybridTime(marker.hybrid_time());
   last_appended_entry_time_ = marker.entry_time();
   // Segments are numbered after the ones that the marker replaced.
```

**File**: `src/yb/consensus/log.h` (modified, +3/-0)
```diff
@@ -261,6 +261,9 @@ class Log : public RefCountedThreadSafe<Log> {
   // returns (0, 0)
   OpId GetLatestEntryOpId() const;
 
+  // Returns the last op that is fsynced, with all ops before it.
+  OpId GetLatestDurableOpId() const;
+
   // Returns the state of the entry with op_id.
   // Starts a background fsync when it is kAppended and already written.
   WalEntryState WalState(const OpId& op_id) EXCLUDES(background_sync_token_mutex_);
```

**File**: `src/yb/consensus/raft_consensus.cc` (modified, +16/-18)
```diff
@@ -195,6 +195,7 @@ DEFINE_UNKNOWN_int32(after_stepdown_delay_election_multiplier, 5,
 TAG_FLAG(after_stepdown_delay_election_multiplier, advanced);
 TAG_FLAG(after_stepdown_delay_election_multiplier, hidden);
 
+DECLARE_bool(enable_quiescent_tablets);
 DECLARE_int32(memory_limit_warn_threshold_percentage);
 
 DEFINE_test_flag(int32, inject_delay_leader_change_role_append_secs, 0,
@@ -313,17 +314,14 @@ DEFINE_test_flag(bool, pause_replica_start_before_triggering_pending_operations,
                  "Whether to pause before triggering pending operations in RaftConsensus::Start");
 
 DEFINE_RUNTIME_bool(enable_wal_sync_on_consensus_update, true,
-    "Whether every UpdateConsensus RPC a replica receives, including a heartbeat carrying no "
-    "operations, re-checks this tablet's WAL against --interval_durable_wal_write_ms and starts "
-    "a background fsync if the oldest unsynced entry is older than that. Without it the interval "
-    "is only ever evaluated when the next append arrives, so a tablet that takes one write and "
-    "then goes quiet can leave that write in the page cache indefinitely. The fsync always runs "
-    "in the background, never on the RPC thread. Scope: UpdateConsensus is received by "
-    "followers, not sent by the leader, so this bounds follower WALs only, and it stops firing "
-    "exactly when heartbeats stop arriving. It does not by itself make an acknowledged write "
-    "majority-durable: at RF=3 a commit needs 2 of 3 acks and the leader is normally one of "
-    "them, so a committed entry can have exactly one bounded copy while the leader's stays "
-    "unsynced. The leader's own WAL, RF=1, and a partitioned node get no bound from this flag.");
+    "Whether every UpdateConsensus RPC a follower receives, and every request a leader prepares "
+    "for a peer, including heartbeats carrying no operations, re-checks this tablet's WAL "
+    "against --interval_durable_wal_write_ms and starts a background fsync if the oldest "
+    "unsynced entry is older than that. Without it the interval is only ever evaluated when the "
+    "next append arrives, so a tablet that takes one write and then goes quiet can leave that "
+    "write in the page cache indefinitely. The fsync always runs in the background, never on the "
+    "RPC thread. It stops firing when heartbeats stop, so RF=1 and a partitioned node get no "
+    "bound from this flag.");
 
 namespace yb::consensus {
 
@@ -2335,9 +2333,8 @@ Result<RaftConsensus::UpdateReplicaResult> RaftConsensus::UpdateReplica(
   // 4 - Mark operations as committed
   RETURN_NOT_OK(MarkOperationsAsCommittedUnlocked(request, deduped_req, last_from_leader));
 
-  if (request.has_all_replicated_op_id()) {
-    all_replicated_index_from_leader_.store(
-        request.all_replicated_op_id().index(), std::memory_order_release);
+  if (request.has_all_durable_op_id()) {
+    queue_->SetAllDurableOpIdFromLeader(OpId::FromPB(request.all_durable_op_id()));
   }
 
   // Fill the response with the current state. We will not mutate anymore state until
@@ -2608,6 +2605,9 @@ void RaftConsensus::FillConsensusResponseOKUnlocked(LWConsensusResponsePB* respo
       response->mutable_status()->mutable_last_received_current_leader());
   response->mutable_status()->set_last_committed_idx(state_->GetCommittedOpIdUnlocked().index);
   state_->GetLastAppliedOpIdUnlocked().ToPB(response->mutable_status()->mutable_last_applied());
+  if (FLAGS_enable_quiescent_tablets) {
+    log_->GetLatestDurableOpId().ToPB(response->mutable_status()->mutable_last_durable());
+  }
 }
 
 void RaftConsensus::FillConsensusResponseError(LWConsensusResponsePB* response,
@@ -3946,10 +3946,8 @@ OpId RaftConsensus::GetAllAppliedOpId() {
   return queue_->GetAllAppliedOpId();
 }
 
-int64_t RaftConsensus::GetAllReplicatedIndex() const {
-  return std::max(
-      queue_->GetAllReplicatedOpId().index,
-      all_replicated_index_from_leader_.load(std::memory_order_acquire));
+OpId RaftConsensus::GetAllDurableOpId() const {
+  return queue_->GetAllDurableOpId();
 }
 
 Status RaftConsensus::CheckReadyAsRbsSource() {
```

**File**: `src/yb/consensus/raft_consensus.h` (modified, +3/-5)
```diff
@@ -264,9 +264,9 @@ class RaftConsensus : public std::enable_shared_from_this<RaftConsensus>,
 
   OpId GetAllAppliedOpId();
 
-  // Index of the last op replicated to all peers, as known by the leader. On a follower it is the
-  // value most recently sent by a leader.
-  int64_t GetAllReplicatedIndex() const;
+  // The last op that all peers, the leader included, fsynced, as known by the leader. On a
+  // follower it is the value most recently sent by a leader.
+  OpId GetAllDurableOpId() const;
 
   struct WalGcRetentionOpIdInfo {
     OpId committed_op_id = OpId::Max();
@@ -794,8 +794,6 @@ class RaftConsensus : public std::enable_shared_from_this<RaftConsensus>,
   // nodes from disturbing the healthy leader.
   std::atomic<MonoTime> withhold_votes_until_;
 
-  std::atomic<int64_t> all_replicated_index_from_leader_{0};
-
   // UUID of new desired leader during stepdown.
   TabletServerId protege_leader_uuid_;
 
```

---

### Incident Patch 3: `721f6483` (2026-12-16)
**Commit Message**: [#36896] YSQL: Fix UPDATE OF triggers on routed partitions by aligning with PG (#39354)

Fixes #36896

This bug was found on the PG 15 code. There, INSERT ... ON CONFLICT DO UPDATE on a partitioned
table could fire the UPDATE OF trigger of the wrong column, if the partition's columns were in a
different order than the root's.

After the PG 19 merge, the triggers fire correctly even without this change. In PG 19,
ExecGetUpdatedCols always reads the updated columns from the root's range table entry when the
relation has a root, and maps them to the partition's column numbers. It no longer looks at
ri_RangeTableIndex.

The real problem is still there. ri_RangeTableIndex should point to the relation's own range table
entry. A routed partition has no entry of its own, so PG sets it to 0. YB sets it to the root's
entry instead, which is wrong. PG 19 only stopped one function from reading it. This change
removes the YB override and the YB code that depended on it. On PG 15, the same change also fixes
the triggers.

The ModifyTable node keeps a ResultRelInfo for each result relation in the plan, and each one
points to its own range table entry through ri_RangeTableIndex. For an INSERT into

**File**: `src/postgres/src/backend/executor/execPartition.c` (modified, +1/-12)
```diff
@@ -526,21 +526,10 @@ ExecInitPartitionInfo(ModifyTableState *mtstate, EState *estate,
 
 	partrel = table_open(partOid, RowExclusiveLock);
 
-	/*
-	 * YB: The result relation's range table index passed into
-	 * InitResultRelInfo later gets used in the YB code-path to fetch range
-	 * table entry during YBExecUpdateAct(). The actual nominalRelation value
-	 * needs to be passed on in order to correctly fetch the entry.
-	 */
-	int			resultRelationIndex = ((!IsYBRelation(firstResultRel) ||
-										partrel->rd_rel->relkind == RELKIND_FOREIGN_TABLE) ?
-									   0 :
-									   (node ? node->nominalRelation : 1));
-
 	leaf_part_rri = makeNode(ResultRelInfo);
 	InitResultRelInfo(leaf_part_rri,
 					  partrel,
-					  resultRelationIndex,
+					  0,
 					  rootResultRelInfo,
 					  estate->es_instrument);
 
```

**File**: `src/postgres/src/backend/executor/nodeModifyTable.c` (modified, +2/-60)
```diff
@@ -99,8 +99,6 @@
 #include "executor/ybModifyTable.h"
 #include "executor/ybOptimizeModifyTable.h"
 #include "optimizer/ybplan.h"
-#include "parser/parse_relation.h"
-#include "parser/parsetree.h"
 #include "pg_yb_utils.h"
 #include "utils/typcache.h"
 
@@ -276,8 +274,6 @@ static TupleTableSlot *YbExecInsertAct(ModifyTableContext *context,
 static void YbFreeInsertOnConflictBatchState(YbInsertOnConflictBatchState *state);
 static void YbDropInsertOnConflictReadSlots(YbInsertOnConflictBatchState *state);
 
-static Bitmapset *YbFetchColumnsMarkedForUpdate(ModifyTableContext *context,
-												ResultRelInfo *resultRelInfo);
 static bool ybCanSkipFetchingTargetTuple(ModifyTable *modifyTable,
 										 Relation targetRel);
 
@@ -2772,22 +2768,8 @@ ExecUpdateAct(ModifyTableContext *context, ResultRelInfo *resultRelInfo,
 		 * This guardrail may be removed in the future. This also helps avoid
 		 * having a dependency on row locking.
 		 */
-		*yb_cols_marked_for_update = YbFetchColumnsMarkedForUpdate(context,
-																   resultRelInfo);
-
-		if (resultRelInfo->ri_NumGeneratedNeededU > 0)
-		{
-			/*
-			 * Include any affected generated columns. Note that generated columns
-			 * are, conceptually, updated after BEFORE triggers have run.
-			 */
-			Bitmapset  *generatedCols = ExecGetExtraUpdatedCols(resultRelInfo,
-																estate);
-
-			Assert(!bms_is_empty(generatedCols));
-			*yb_cols_marked_for_update = bms_union(*yb_cols_marked_for_update,
-												   generatedCols);
-		}
+		*yb_cols_marked_for_update =
+			bms_copy(ExecGetAllUpdatedCols(resultRelInfo, estate));
 
 		ModifyTable *plan = (ModifyTable *) context->mtstate->ps.plan;
 
@@ -6988,46 +6970,6 @@ yb_check_constr_cleanup:;
 	return retval;
 }
 
-/*
- * Function to return a bitmapset of columns that are marked for update by the
- * planner.
- */
-Bitmapset *
-YbFetchColumnsMarkedForUpdate(ModifyTableContext *context,
-							  ResultRelInfo *partitionRelInfo)
-{
-	/*
-	 * ExecGetUpdatedCols() returns the columns marked for update, mapped to
-	 * partitionRelInfo's own attribute numbers.  It handles both shapes:
-	 * - If partitionRelInfo is the root target relation, its updatedCols are
-	 *   read directly from its RTEPermissionInfo.
-	 * - If partitionRelInfo is a child partition, its RTE has perminfoindex == 0
-	 *   (only the root target relation carries an RTEPermissionInfo), so
-	 *   ExecGetUpdatedCols() fetches the root's updated columns and remaps them
-	 *   via the root-to-child attribute map, taking care of column order
-	 *   differences in the process.
-	 *
-	 * The remap matters for e.g. an ON CONFLICT .. DO UPDATE query on a
-	 * partitioned table. In such cases, the plan state may not hold details of
-	 * the correct partition whose tuple is to be updated, as the tuple may not
-	 * have been routed at planning time. Moreover, the partition has defined its
-	 * columns in an order that is different to that of the root table. In such
-	 * cases, it is essential to re-map the attribute numbers in the updated
-	 * columns bitmapset to that of the partition's.
-	 * For example:
-	 * A parent table 'base' has columns in the order [a, b, c] while one of its
-	 * partitions 'p1' has columns in the order [b, c, a].
-	 * Suppose columns 'a' and 'b' are marked for update.
-	 * The planner will produce the following bitmapset: {a -> 10, b -> 11}
-	 * based on 'base' while the correct mapping for 'p1' is as follows:
-	 * {b -> 10, a -> 12}.
-	 *
-	 * The caller takes ownership of and frees the returned set, so return a
-	 * copy rather than an RTEPermissionInfo's own bitmap.
-	 */
-	return bms_copy(ExecGetUpdatedCols(partitionRelInfo, context->estate));
-}
-
 /*
  * YB: Returns true if this ModifyTable can be executed by a single RPC,
  * without an initial table scan fetching a target tuple.
```

**File**: `src/postgres/src/test/regress/expected/yb.orig.partition_out_of_order.out` (modified, +253/-0)
```diff
@@ -277,3 +277,256 @@ SELECT * FROM base ORDER BY a;
  32 | bazzyyx | t
 (3 rows)
 
+-- GH-36896: ON CONFLICT DO UPDATE on a routed partition must fire the
+-- UPDATE OF <col> triggers of the updated column, using the partition's
+-- attribute numbers. A plain UPDATE is the control.
+CREATE FUNCTION gh36896_say() RETURNS trigger LANGUAGE plpgsql AS
+  $$BEGIN RAISE NOTICE 'fired %', TG_NAME; RETURN NEW; END$$;
+-- Partition with reordered columns.
+CREATE TABLE t (a int, b int, c int, PRIMARY KEY (a)) PARTITION BY RANGE (a);
+CREATE TABLE t_p (c int, b int, a int NOT NULL, PRIMARY KEY (a));
+ALTER TABLE t ATTACH PARTITION t_p FOR VALUES FROM (0) TO (100);
+CREATE TRIGGER upd_c AFTER UPDATE OF c ON t FOR EACH ROW EXECUTE FUNCTION gh36896_say();
+CREATE TRIGGER upd_a BEFORE UPDATE OF a ON t FOR EACH ROW EXECUTE FUNCTION gh36896_say();
+INSERT INTO t VALUES (1, 1, 1);
+INSERT INTO t VALUES (1, 5, 5) ON CONFLICT (a) DO UPDATE SET c = EXCLUDED.c;
+NOTICE:  fired upd_c
+UPDATE t SET c = 9 WHERE a = 1;
+NOTICE:  fired upd_c
+SELECT * FROM t;
+ a | b | c 
+---+---+---
+ 1 | 1 | 9
+(1 row)
+
+DROP TABLE t;
+-- Partition with a dropped column, so attribute numbers shift without a
+-- visible reorder.
+CREATE TABLE t (a int, b int, c int, PRIMARY KEY (a)) PARTITION BY RANGE (a);
+CREATE TABLE t_p (x int, a int NOT NULL, b int, c int, PRIMARY KEY (a));
+ALTER TABLE t_p DROP COLUMN x;
+ALTER TABLE t ATTACH PARTITION t_p FOR VALUES FROM (0) TO (100);
+CREATE TRIGGER upd_b AFTER UPDATE OF b ON t FOR EACH ROW EXECUTE FUNCTION gh36896_say();
+INSERT INTO t VALUES (1, 1, 1);
+INSERT INTO t VALUES (1, 5, 5) ON CONFLICT (a) DO UPDATE SET b = EXCLUDED.b;
+NOTICE:  fired upd_b
+UPDATE t SET b = 9 WHERE a = 1;
+NOTICE:  fired upd_b
+SELECT * FROM t;
+ a | b | c 
+---+---+---
+ 1 | 9 | 1
+(1 row)
+
+DROP TABLE t;
+-- Two levels: only the sub-partition is reordered.
+CREATE TABLE t (a int, b int, c int, PRIMARY KEY (a)) PARTITION BY RANGE (a);
+CREATE TABLE t_mid PARTITION OF t FOR VALUES FROM (0) TO (100) PARTITION BY RANGE (a);
+CREATE TABLE t_leaf (c int, b int, a int NOT NULL, PRIMARY KEY (a));
+ALTER TABLE t_mid ATTACH PARTITION t_leaf FOR VALUES FROM (0) TO (50);
+CREATE TRIGGER upd_c AFTER UPDATE OF c ON t FOR EACH ROW EXECUTE FUNCTION gh36896_say();
+INSERT INTO t VALUES (1, 1, 1);
+INSERT INTO t VALUES (1, 5, 5) ON CONFLICT (a) DO UPDATE SET c = EXCLUDED.c;
+NOTICE:  fired upd_c
+UPDATE t SET c = 9 WHERE a = 1;
+NOTICE:  fired upd_c
+SELECT * FROM t;
+ a | b | c 
+---+---+---
+ 1 | 1 | 9
+(1 row)
+
+DROP TABLE t;
+-- Trigger defined on the reordered partition itself. ON CONFLICT through the
+-- parent routes the row; ON CONFLICT on the partition does not.
+CREATE TABLE t (a int, b int, c int, PRIMARY KEY (a)) PARTITION BY RANGE (a);
+CREATE TABLE t_p (c int, b int, a int NOT NULL, PRIMARY KEY (a));
+ALTER TABLE t ATTACH PARTITION t_p FOR VALUES FROM (0) TO (100);
+CREATE TRIGGER p_upd_c AFTER UPDATE OF c ON t_p FOR EACH ROW EXECUTE FUNCTION gh36896_say();
+INSERT INTO t VALUES (1, 1, 1);
+INSERT INTO t VALUES (1, 5, 5) ON CONFLICT (a) DO UPDATE SET c = EXCLUDED.c;
+NOTICE:  fired p_upd_c
+INSERT INTO t_p (a, b, c) VALUES (1, 6, 6) ON CONFLICT (a) DO UPDATE SET c = EXCLUDED.c;
+NOTICE:  fired p_upd_c
+SELECT * FROM t;
+ a | b | c 
+---+---+---
+ 1 | 1 | 6
+(1 row)
+
+DROP TABLE t;
+DROP FUNCTION gh36896_say;
+-- GH-36896: more cases where the routed partition's attribute numbers differ
+-- from the root's.
+CREATE FUNCTION gh36896_log() RETURNS trigger LANGUAGE plpgsql AS $$
+BEGIN
+  IF TG_OP = 'DELETE' THEN
+    RAISE NOTICE '% (% %) on %: %', TG_NAME, TG_WHEN, TG_OP, TG_TABLE_NAME, OLD;
+    RETURN OLD;
+  END IF;
+  RAISE NOTICE '% (% %) on %: %', TG_NAME, TG_WHEN, TG_OP, TG_TABLE_NAME, NEW;
+  RETURN NEW;
+END$$;
+-- Multi-row ON CONFLICT DO UPDATE across a partition with the root's layout
+-- and a reordered partition.
+CREATE TABLE t (a int, b int, c int, PRIMARY KEY (a)) PARTITION BY RANGE (a);
+CREATE TABLE t_1 PARTITION OF t FOR VALUES FROM (0) TO (10);
+CREATE TABLE t_2 (c int, b int, a int NOT NULL, PRIMARY KEY (a));
+ALTER TABLE t ATTACH PARTITION t_2 FOR VALUES FROM (10) TO (20);
+CREATE TRIGGER upd_c AFTER UPDATE OF c ON t FOR EACH ROW EXECUTE FUNCTION gh36896_log();
+CREATE TRIGGER upd_a AFTER UPDATE OF a ON t FOR EACH ROW EXECUTE FUNCTION gh36896_log();
+INSERT INTO t VALUES (1, 1, 1), (11, 11, 11);
+INSERT INTO t VALUES (1, 2, 2), (11, 12, 12)
+  ON CONFLICT (a) DO UPDATE SET c = EXCLUDED.c RETURNING *;
+NOTICE:  upd_c (AFTER UPDATE) on t_1: (1,1,2)
+NOTICE:  upd_c (AFTER UPDATE) on t_2: (12,11,11)
+ a  | b  | c  
+----+----+----
+  1 |  1 |  2
+ 11 | 11 | 12
+(2 rows)
+
+SELECT * FROM t ORDER BY a;
+ a  | b  | c  
+----+----+----
+  1 |  1 |  2
+ 11 | 11 | 12
+(2 rows)
+
+DROP TABLE t;
+-- Cross-partition UPDATE (row movement) into and out of a reordered
+-- partition fires DELETE and INSERT triggers with the right row layout.
+CREATE TABLE t (a int, b text, c int, PRIMARY KEY (a)) PARTITION BY RANGE (a);
```

**File**: `src/postgres/src/test/regress/sql/yb.orig.partition_out_of_order.sql` (modified, +136/-0)
```diff
@@ -120,3 +120,139 @@ UPDATE base SET (b, c, a) = (SELECT base.b || 'y', base.c, base.a + 1);
 INSERT INTO base (a, b) VALUES (12, 'foo'), (32, 'baz') ON CONFLICT(a) DO UPDATE SET (a, b) = (SELECT EXCLUDED.a, base.b || 'x');
 
 SELECT * FROM base ORDER BY a;
+
+-- GH-36896: ON CONFLICT DO UPDATE on a routed partition must fire the
+-- UPDATE OF <col> triggers of the updated column, using the partition's
+-- attribute numbers. A plain UPDATE is the control.
+CREATE FUNCTION gh36896_say() RETURNS trigger LANGUAGE plpgsql AS
+  $$BEGIN RAISE NOTICE 'fired %', TG_NAME; RETURN NEW; END$$;
+-- Partition with reordered columns.
+CREATE TABLE t (a int, b int, c int, PRIMARY KEY (a)) PARTITION BY RANGE (a);
+CREATE TABLE t_p (c int, b int, a int NOT NULL, PRIMARY KEY (a));
+ALTER TABLE t ATTACH PARTITION t_p FOR VALUES FROM (0) TO (100);
+CREATE TRIGGER upd_c AFTER UPDATE OF c ON t FOR EACH ROW EXECUTE FUNCTION gh36896_say();
+CREATE TRIGGER upd_a BEFORE UPDATE OF a ON t FOR EACH ROW EXECUTE FUNCTION gh36896_say();
+INSERT INTO t VALUES (1, 1, 1);
+INSERT INTO t VALUES (1, 5, 5) ON CONFLICT (a) DO UPDATE SET c = EXCLUDED.c;
+UPDATE t SET c = 9 WHERE a = 1;
+SELECT * FROM t;
+DROP TABLE t;
+-- Partition with a dropped column, so attribute numbers shift without a
+-- visible reorder.
+CREATE TABLE t (a int, b int, c int, PRIMARY KEY (a)) PARTITION BY RANGE (a);
+CREATE TABLE t_p (x int, a int NOT NULL, b int, c int, PRIMARY KEY (a));
+ALTER TABLE t_p DROP COLUMN x;
+ALTER TABLE t ATTACH PARTITION t_p FOR VALUES FROM (0) TO (100);
+CREATE TRIGGER upd_b AFTER UPDATE OF b ON t FOR EACH ROW EXECUTE FUNCTION gh36896_say();
+INSERT INTO t VALUES (1, 1, 1);
+INSERT INTO t VALUES (1, 5, 5) ON CONFLICT (a) DO UPDATE SET b = EXCLUDED.b;
+UPDATE t SET b = 9 WHERE a = 1;
+SELECT * FROM t;
+DROP TABLE t;
+-- Two levels: only the sub-partition is reordered.
+CREATE TABLE t (a int, b int, c int, PRIMARY KEY (a)) PARTITION BY RANGE (a);
+CREATE TABLE t_mid PARTITION OF t FOR VALUES FROM (0) TO (100) PARTITION BY RANGE (a);
+CREATE TABLE t_leaf (c int, b int, a int NOT NULL, PRIMARY KEY (a));
+ALTER TABLE t_mid ATTACH PARTITION t_leaf FOR VALUES FROM (0) TO (50);
+CREATE TRIGGER upd_c AFTER UPDATE OF c ON t FOR EACH ROW EXECUTE FUNCTION gh36896_say();
+INSERT INTO t VALUES (1, 1, 1);
+INSERT INTO t VALUES (1, 5, 5) ON CONFLICT (a) DO UPDATE SET c = EXCLUDED.c;
+UPDATE t SET c = 9 WHERE a = 1;
+SELECT * FROM t;
+DROP TABLE t;
+-- Trigger defined on the reordered partition itself. ON CONFLICT through the
+-- parent routes the row; ON CONFLICT on the partition does not.
+CREATE TABLE t (a int, b int, c int, PRIMARY KEY (a)) PARTITION BY RANGE (a);
+CREATE TABLE t_p (c int, b int, a int NOT NULL, PRIMARY KEY (a));
+ALTER TABLE t ATTACH PARTITION t_p FOR VALUES FROM (0) TO (100);
+CREATE TRIGGER p_upd_c AFTER UPDATE OF c ON t_p FOR EACH ROW EXECUTE FUNCTION gh36896_say();
+INSERT INTO t VALUES (1, 1, 1);
+INSERT INTO t VALUES (1, 5, 5) ON CONFLICT (a) DO UPDATE SET c = EXCLUDED.c;
+INSERT INTO t_p (a, b, c) VALUES (1, 6, 6) ON CONFLICT (a) DO UPDATE SET c = EXCLUDED.c;
+SELECT * FROM t;
+DROP TABLE t;
+DROP FUNCTION gh36896_say;
+
+-- GH-36896: more cases where the routed partition's attribute numbers differ
+-- from the root's.
+CREATE FUNCTION gh36896_log() RETURNS trigger LANGUAGE plpgsql AS $$
+BEGIN
+  IF TG_OP = 'DELETE' THEN
+    RAISE NOTICE '% (% %) on %: %', TG_NAME, TG_WHEN, TG_OP, TG_TABLE_NAME, OLD;
+    RETURN OLD;
+  END IF;
+  RAISE NOTICE '% (% %) on %: %', TG_NAME, TG_WHEN, TG_OP, TG_TABLE_NAME, NEW;
+  RETURN NEW;
+END$$;
+-- Multi-row ON CONFLICT DO UPDATE across a partition with the root's layout
+-- and a reordered partition.
+CREATE TABLE t (a int, b int, c int, PRIMARY KEY (a)) PARTITION BY RANGE (a);
+CREATE TABLE t_1 PARTITION OF t FOR VALUES FROM (0) TO (10);
+CREATE TABLE t_2 (c int, b int, a int NOT NULL, PRIMARY KEY (a));
+ALTER TABLE t ATTACH PARTITION t_2 FOR VALUES FROM (10) TO (20);
+CREATE TRIGGER upd_c AFTER UPDATE OF c ON t FOR EACH ROW EXECUTE FUNCTION gh36896_log();
+CREATE TRIGGER upd_a AFTER UPDATE OF a ON t FOR EACH ROW EXECUTE FUNCTION gh36896_log();
+INSERT INTO t VALUES (1, 1, 1), (11, 11, 11);
+INSERT INTO t VALUES (1, 2, 2), (11, 12, 12)
+  ON CONFLICT (a) DO UPDATE SET c = EXCLUDED.c RETURNING *;
+SELECT * FROM t ORDER BY a;
+DROP TABLE t;
+-- Cross-partition UPDATE (row movement) into and out of a reordered
+-- partition fires DELETE and INSERT triggers with the right row layout.
+CREATE TABLE t (a int, b text, c int, PRIMARY KEY (a)) PARTITION BY RANGE (a);
+CREATE TABLE t_1 PARTITION OF t FOR VALUES FROM (0) TO (10);
+CREATE TABLE t_2 (c int, b text, a int NOT NULL, PRIMARY KEY (a));
+ALTER TABLE t ATTACH PARTITION t_2 FOR VALUES FROM (10) TO (20);
+CREATE TRIGGER bef_ins BEFORE INSERT ON t FOR EACH ROW EXECUTE FUNCTION gh36896_log();
+CREATE TRIGGER aft_ins AFTER INSERT ON t FOR EACH ROW EXECUTE FUNCTION gh36896_log();
+CREATE TRIGGER bef_del BEFORE DELETE ON t FOR EACH ROW EXECUTE FUNCTI
```

#### Recent Merged Pull Requests:
- **PR #41091** (closed): [PLAT-24365] YBA: Allow entering the GCS federated IAM audience directly (@shashwat-yb)
- **PR #41086** (2026-12-16): [BACKPORT 2026.1][#40954] DocDB: yb_thin_client: stamp every continuation of a batch with the batch's read time (#40955) (@arpang)
- **PR #41085** (2026-12-16): [BACKPORT 2026.2][#40954] DocDB: yb_thin_client: stamp every continuation of a batch with the batch's read time (#40955) (@arpang)
- **PR #41079** (2026-12-16): [BACKPORT 2.31.0.7521][PLAT-22944] YBA: Non-restart gflags upgrade drops yb_enable_cbo=on in ysql_pg_conf_csv on VM universes (@asc-073-yb)
- **PR #41077** (closed): [#37958] Docs: Add online schema changes to the DDL correctness page (@pao214)
- **PR #41076** (closed): [#37958] Docs: Add a DDL correctness and concurrency troubleshooting page (@pao214)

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

## X. [#35808] YSQL: Fix crash in CREATE INDEX with a whole-row reference in its predi

**RULE**:
When implementing operations in `src/postgres/src/backend/access/yb_scan/yb_scan_core.c`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in yugabyte/yugabyte-db. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `fdac1dd3`: [#35808] YSQL: Fix crash in CREATE INDEX with a whole-row reference in its predicate or expressions. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/postgres/src/backend/access/yb_scan/yb_scan_core.c`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c
// Verified production-grade fix pattern:
		if (attnum == InvalidAttrNumber)
		{
			/*
			 * A whole-row reference in the index expressions or predicate.
			 * ybcBuildRequiredAttrs fetches every column for a varattno 0
			 * target.
			 */
			var = makeVar(varno,
						  InvalidAttrNumber,
						  RelationGetForm(relation)->reltype,
						  -1,		/* typmod */
						  InvalidOid,	/* collation */
						  0);		/* varlevelsup */
		}
		else
		{
			/*
			 * Only non-system columns should be in required_attrs. ybctid is
			 * handled separately above, and other system columns cannot be
			 * indexed.
			 */
			Assert(attnum > 0);
			/*
			 * Verify the column exists and is not dropped. The parser should
			 * have already rejected any attempt to create an index on a
			 * dropped or non-existent column, so this is just a sanity check.
			 */
			Assert(attnum <= tupdesc->natts);
			attr = TupleDescAttr(tupdesc, attnum - 1);
			Assert(!attr->attisdropped);

			var = makeVar(varno,
						  attnum,
						  attr->atttypid,
						  attr->atttypmod,
						  attr->attcollation,
						  0);	/* varlevelsup */
		}
```

**NEGATIVE CONSTRAINT**:
```c
// Induced defect failure mode:
		/*
		 * Only non-system columns should be in required_attrs. ybctid is
		 * handled separately above, and other system columns cannot be indexed.
		 */
		Assert(attnum > 0);
		/*
		 * Verify the column exists and is not dropped. The parser should have
		 * already rejected any attempt to create an index on a dropped or
		 * non-existent column, so this is just a sanity check.
		 */
		Assert(attnum <= tupdesc->natts);
		attr = TupleDescAttr(tupdesc, attnum - 1);
		Assert(!attr->attisdropped);

		var = makeVar(varno,
					  attnum,
					  attr->atttypid,
					  attr->atttypmod,
					  attr->attcollation,
					  0);	/* varlevelsup */
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `fdac1dd3` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
