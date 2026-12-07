# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: apache-eventmesh-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "apache-eventmesh-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-07T13:42:02.049Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-apache-eventmesh-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache-eventmesh-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-07T13:42:02.049Z`  
> **Learning ID**: `LEARN-EVO-apache-eventmesh-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), I (Content & Information Intelligence), G (Architecture Intelligence), B (Product Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 84%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from apache-eventmesh-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/apache-eventmesh-learnings.md`  
> **Source**: github ([https://github.com/apache/eventmesh](https://github.com/apache/eventmesh))  
> **Source Version**: `1c228b05`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-07T13:41:39.996Z  
> **Learning ID**: `learn-github-apache-eventmesh`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): apache/eventmesh

> **Canonical Artifact**: `07_PROJECT_LEARNING/apache-eventmesh-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/apache/eventmesh](https://github.com/apache/eventmesh))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-07T13:41:39.856Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `apache/eventmesh`
- **Description**: EventMesh is a new generation serverless event middleware for building distributed event-driven applications.
- **Primary Language / Ecosystem**: Java
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 1764 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `eventmesh-sdks/eventmesh-sdk-go/common/utils/ip.go`
```
// Licensed to the Apache Software Foundation (ASF) under one or more
// contributor license agreements.  See the NOTICE file distributed with
// this work for additional information regarding copyright ownership.
// The ASF licenses this file to You under the Apache License, Version 2.0
// (the "License"); you may not use this file except in compliance with
// the License.  You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package utils

import (
	"github.com/apache/eventmesh/eventmesh-sdk-go/log"

	"net"
	"sync"
)

var (
	// hostIP hold the client ip for current machine
	hostIPv4 string

	// ipOnce once to set the hostIP
	ipOnce sync.Once
)

// HostIPV4 return the current client ip v4
func HostIPV4() string {
	ipOnce.Do(func() {
		addrs, err := net.InterfaceAddrs()
		if err != nil {
			log.Panicf("get client ipv4, enum addrs err:%v", err)
		}
		for _, addr := range addrs {
			if ipnet, ok := addr.(*net.IPNet); ok && !ipnet.IP.IsLoopback() {
				if ipnet.IP.To4() != nil {
					hostIPv4 = ipnet.IP.String()
				}
			}
		}
		if hostIPv4 == "" {
			log.Panicf("get client ipv4 is empty")
		}
	})
	return hostIPv4
}

```

### Core Architecture Module: `eventmesh-sdks/eventmesh-sdk-go/common/utils/json_utils.go`
```
// Licensed to the Apache Software Foundation (ASF) under one or more
// contributor license agreements.  See the NOTICE file distributed with
// this work for additional information regarding copyright ownership.
// The ASF licenses this file to You under the Apache License, Version 2.0
// (the "License"); you may not use this file except in compliance with
// the License.  You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package utils

import (
	"encoding/json"

	"github.com/apache/eventmesh/eventmesh-sdk-go/log"
)

func MarshalJsonBytes(obj interface{}) []byte {
	ret, err := json.Marshal(obj)
	if err != nil {
		log.Fatalf("Failed to marshal json")
	}
	return ret
}

func MarshalJsonString(obj interface{}) string {
	return string(MarshalJsonBytes(obj))
}

func UnMarshalJsonBytes(data []byte, obj interface{}) {
	err := json.Unmarshal(data, obj)
	if err != nil {
		log.Fatalf("Failed to unmarshal json")
	}
}

func UnMarshalJsonString(data string, obj interface{}) {
	UnMarshalJsonBytes([]byte(data), obj)
}

```

### Core Architecture Module: `eventmesh-sdks/eventmesh-sdk-go/common/utils/pid.go`
```
// Licensed to the Apache Software Foundation (ASF) under one or more
// contributor license agreements.  See the NOTICE file distributed with
// this work for additional information regarding copyright ownership.
// The ASF licenses this file to You under the Apache License, Version 2.0
// (the "License"); you may not use this file except in compliance with
// the License.  You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package utils

import (
	"fmt"
	"os"
	"sync"
)

var (
	// pid the current running process id
	pid string

	// pidOnce make sure get pid once
	pidOnce sync.Once
)

// CurrentPID return the current running process id
func CurrentPID() string {
	pidOnce.Do(func() {
		pid = fmt.Sprintf("%v", os.Getpid())
	})
	return pid
}

```

### Core Architecture Module: `eventmesh-sdks/eventmesh-sdk-go/common/utils/random_utils.go`
```
// Licensed to the Apache Software Foundation (ASF) under one or more
// contributor license agreements.  See the NOTICE file distributed with
// this work for additional information regarding copyright ownership.
// The ASF licenses this file to You under the Apache License, Version 2.0
// (the "License"); you may not use this file except in compliance with
// the License.  You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package utils

import (
	"math/rand"
	"time"
)

var letters = []rune("abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789")
var numbers = []rune("0123456789")

func init() {
	rand.Seed(time.Now().UnixNano())
}

func RandomStr(length uint32) string {
	if length == 0 {
		return ""
	}
	ret := make([]rune, 0, length)
	for i := 0; i < int(length); i++ {
		ret = append(ret, letters[rand.Intn(len(letters))])
	}
	return string(ret)
}

func RandomNumberStr(length uint32) string {
	if length == 0 {
		return ""
	}
	ret := make([]rune, 0, length)
	for i := 0; i < int(length); i++ {
		ret = append(ret, numbers[rand.Intn(len(numbers))])
	}
	return string(ret)
}

```

### Core Architecture Module: `eventmesh-sdks/eventmesh-sdk-go/grpc/fake_webhookserver.go`
```
// Licensed to the Apache Software Foundation (ASF) under one or more
// contributor license agreements.  See the NOTICE file distributed with
// this work for additional information regarding copyright ownership.
// The ASF licenses this file to You under the Apache License, Version 2.0
// (the "License"); you may not use this file except in compliance with
// the License.  You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package grpc

import (
	"context"
	"fmt"
	"io/ioutil"
	"net/http"
	"strings"
)

// runWebhookServer start a webhook server for fake server on
// subscribe topic with webhook
// need to call srv.Shutdown() to close the http.Server gracefully
func runWebhookServer(ctx context.Context) {
	mux := http.NewServeMux()
	mux.HandleFunc("/onmessage", func(writer http.ResponseWriter, request *http.Request) {
		buf, err := ioutil.ReadAll(request.Body)
		if err != nil {
			fmt.Printf("read webhook msg from body, err:%v", err)
			writer.WriteHeader(http.StatusOK)
			writer.Write([]byte("read body err"))
			return
		}
		requestStr := strings.Replace(string(buf), "\n", "", -1)
		fmt.Printf("got webhook msg:%s\n", requestStr)
		writer.WriteHeader(http.StatusOK)
		writer.Write([]byte("OK"))
	})
	srv := &http.Server{
		Addr:    ":8080",
		Handler: mux,
	}
	go func() {
		if err := srv.ListenAndServe(); err != nil {
			return
		}
		fmt.Println("http server shutdown")
	}()

	select {
	case <-ctx.Done():
		srv.Shutdown(context.TODO())
	}
}

```

### Core Architecture Module: `eventmesh-sdks/eventmesh-sdk-go/http/utils/http_utils.go`
```
// Licensed to the Apache Software Foundation (ASF) under one or more
// contributor license agreements.  See the NOTICE file distributed with
// this work for additional information regarding copyright ownership.
// The ASF licenses this file to You under the Apache License, Version 2.0
// (the "License"); you may not use this file except in compliance with
// the License.  You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package utils

import (
	"github.com/apache/eventmesh/eventmesh-sdk-go/http/model"
	"io/ioutil"
	nethttp "net/http"
	"net/url"
	"strings"
)

func HttpPost(client *nethttp.Client, uri string, requestParam *model.RequestParam) string {

	data := url.Values{}
	body := requestParam.Body()
	for key := range body {
		data.Set(key, body[key])
	}

	req, err := nethttp.NewRequest(nethttp.MethodPost, uri, strings.NewReader(data.Encode()))
	if err != nil {
	}

	req.Header.Set("Content-Type", "application/x-www-form-urlencoded; charset=UTF-8")

	headers := requestParam.Headers()
	for header := range headers {
		req.Header[header] = []string{headers[header]}
	}

	resp, err := client.Do(req)
	if err != nil {
	}

	defer resp.Body.Close()

	respBody, err := ioutil.ReadAll(resp.Body)
	if err != nil {
	}

	return string(respBody)
}

```

### Core Architecture Module: `eventmesh-sdks/eventmesh-sdk-go/tcp/utils/message_utils.go`
```
// Licensed to the Apache Software Foundation (ASF) under one or more
// contributor license agreements.  See the NOTICE file distributed with
// this work for additional information regarding copyright ownership.
// The ASF licenses this file to You under the Apache License, Version 2.0
// (the "License"); you may not use this file except in compliance with
// the License.  You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package utils

import (
	cloudevents "github.com/cloudevents/sdk-go/v2"

	gcommon "github.com/apache/eventmesh/eventmesh-sdk-go/common"
	"github.com/apache/eventmesh/eventmesh-sdk-go/common/protocol/tcp"
	"github.com/apache/eventmesh/eventmesh-sdk-go/common/utils"
	"github.com/apache/eventmesh/eventmesh-sdk-go/log"
	"github.com/apache/eventmesh/eventmesh-sdk-go/tcp/common"
)

const seqLength = 10

func BuildPackage(message interface{}, command tcp.Command) tcp.Package {
	header := tcp.NewHeader(command, 0, "", utils.RandomNumberStr(seqLength))
	pkg := tcp.NewPackage(header)

	if _, ok := message.(cloudevents.Event); ok {
		event := message.(cloudevents.Event)
		eventBytes, err := event.MarshalJSON()
		if err != nil {
			log.Fatalf("Failed to marshal cloud event")
		}

		pkg.Header.PutProperty(gcommon.Constants.PROTOCOL_TYPE, common.EventMeshCommon.CLOUD_EVENTS_PROTOCOL_NAME)
		pkg.Header.PutProperty(gcommon.Constants.PROTOCOL_VERSION, event.SpecVersion())
		pkg.Header.PutProperty(gcommon.Constants.PROTOCOL_DESC, utils.RandomStr(seqLength))
		pkg.Body = eventBytes
	}

	return pkg
}

func BuildHelloPackage(agent tcp.UserAgent) tcp.Package {
	header := tcp.NewHeader(tcp.DefaultCommand.HELLO_REQUEST, 0, "", utils.RandomNumberStr(seqLength))
	msg := tcp.NewPackage(header)
	msg.Body = agent
	return msg
}

func BuildHeartBeatPackage() tcp.Package {
	header := tcp.NewHeader(tcp.DefaultCommand.HEARTBEAT_REQUEST, 0, "", utils.RandomNumberStr(seqLength))
	msg := tcp.NewPackage(header)
	return msg
}

```

### Core Architecture Module: `eventmesh-sdks/eventmesh-sdk-rust/src/common/grpc_eventmesh_message_utils.rs`
```
/*
 * Licensed to the Apache Software Foundation (ASF) under one or more
 * contributor license agreements.  See the NOTICE file distributed with
 * this work for additional information regarding copyright ownership.
 * The ASF licenses this file to You under the Apache License, Version 2.0
 * (the "License"); you may not use this file except in compliance with
 * the License.  You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

use std::any::Any;
use std::collections::{HashMap, HashSet};
use std::fmt::Debug;
use std::time::{SystemTime, UNIX_EPOCH};

use cloudevents::Data::String as EventString;
use cloudevents::{AttributesReader, Data, Event, EventBuilder, EventBuilderV10};
use tonic::transport::Uri;

use crate::common::constants::{DataContentType, SpecVersion, DEFAULT_EVENTMESH_MESSAGE_TTL};
use crate::common::{ProtocolKey, RandomStringUtils};
use crate::config::EventMeshGrpcClientConfig;
use crate::model::message::EventMeshMessage;
use crate::model::response::EventMeshResponse;
use crate::model::subscription::SubscriptionItem;
use crate::model::EventMeshProtocolType;
use crate::proto_cloud_event::{PbAttr, PbCloudEvent, PbCloudEventAttributeValue, PbData};

pub struct ProtoSupport;

impl ProtoSupport {
    pub fn is_text_content(content_type: &str) -> bool {
        if content_type.is_empty() {
            return false;
        }

        content_type.starts_with("text/")
            || content_type == "application/json"
            || content_type == "application/xml"
            || content_type.ends_with("+json")
            || content_type.ends_with("+xml")
    }

    pub fn is_proto_content(content_type: &str) -> bool {
        content_type == "application/protobuf"
    }
}

pub struct EventMeshCloudEventUtils;

impl EventMeshCloudEventUtils {
    const CLOUD_EVENT_TYPE: &'static str = "org.apache.eventmesh";

    pub fn build_common_cloud_event_attributes(
        client_config: &EventMeshGrpcClientConfig,
        protocol_type: EventMeshProtocolType,
    ) -> HashMap<String, PbCloudEventAttributeValue> {
        let mut attribute_value_map = HashMap::with_capacity(64);
        attribute_value_map.insert(
            ProtocolKey::ENV.to_string(),
            PbCloudEventAttributeValue {
                attr: Some(PbAttr::CeString(client_config.env.clone())),
            },
        );
        attribute_value_map.insert(
            ProtocolKey::IDC.to_string(),
            PbCloudEventAttributeValue {
                attr: Some(PbAttr::CeString(client_config.idc.clone())),
            },
        );
        attribute_value_map.insert(
            ProtocolKey::IP.to_string(),
            PbCloudEventAttributeValue {
                attr: Some(PbAttr::CeString(crate::common::local_ip::get_local_ip_v4())),
            },
        );
        attribute_value_map.insert(
            ProtocolKey::PID.to_string(),
            PbCloudEventAttributeValue {
                attr: Some(PbAttr::CeString(std::process::id().to_string())),
            },
        );
        attribute_value_map.insert(
            ProtocolKey::SYS.to_string(),
            PbCloudEventAttributeValue {
                attr: Some(PbAttr::CeString(client_config.sys.clone())),
            },
        );
        attribute_value_map.insert(
            ProtocolKey::LANGUAGE.to_string(),
            PbCloudEventAttributeValue {
                attr: Some(PbAttr::CeString(client_config.language.clone())),
            },
        );
        attribute_value_map.insert(
            ProtocolKey::USERNAME.to_string(),
            PbCloudEventAttributeValue {
                attr: Some(PbAttr::CeString(client_config.user_name.clone())),
            },
        );
        attribute_value_map.insert(
            ProtocolKey::PASSWD.to_string(),
            PbCloudEventAttributeValue {
                attr: Some(PbAttr::CeString(client_config.password.clone())),
            },
        );
        attribute_value_map.insert(
            ProtocolKey::PROTOCOL_TYPE.to_string(),
            PbCloudEventAttributeValue {
                attr: Some(PbAttr::CeString(
                    protocol_type.protocol_type_name().to_string(),
                )),
            },
        );
        attribute_value_map.insert(
            ProtocolKey::PROTOCOL_VERSION.to_string(),
            PbCloudEventAttributeValue {
                attr: Some(PbAttr::CeString(SpecVersion::V1.to_string())),
            },
        );
        attribute_value_map
    }

    pub fn build_event_subscription(
        client_config: &EventMeshGrpcClientConfig,
        protocol_type: EventMeshProtocolType,
        url: &str,
        subscription_items: &[SubscriptionItem],
    ) -> Option<PbCloudEvent> {
        if subscription_items.is_empty() {
            return None;
        }
        let subscription_item_set: HashSet<SubscriptionItem> =
            subscription_items.iter().cloned().collect();
        let mut attribute_value_map =
            Self::build_common_cloud_event_attributes(client_config, protocol_type);
        attribute_value_map.insert(
            ProtocolKey::CONSUMERGROUP.to_string(),
            PbCloudEventAttributeValue {
                attr: Some(PbAttr::CeString(client_config.consumer_group.clone()?)),
            },
        );
        attribute_value_map.insert(
            ProtocolKey::DATA_CONTENT_TYPE.to_string(),
            PbCloudEventAttributeValue {
                attr: Some(PbAttr::CeString(DataContentType::JSON.to_string())),
            },
        );
        if !url.trim().is_empty() {
            attribute_value_map.insert(
                ProtocolKey::URL.to_string(),
                PbCloudEventAttributeValue {
                    attr: Some(PbAttr::CeString(url.to_string())),
                },
            );
        }
        let subscription_item_json = serde_json::to_string(&subscription_item_set);
        if subscription_item_json.is_err() {
            return None;
        }
        Some(PbCloudEvent {
            id: RandomStringUtils::generate_uuid(),
            source: Uri::builder()
                .path_and_query("/")
                .build()
                .unwrap()
                .to_string(),
            spec_version: SpecVersion::V1.to_string(),
            r#type: Self::CLOUD_EVENT_TYPE.to_string(),
            attributes: attribute_value_map,
            data: Some(PbData::TextData(subscription_item_json.unwrap())),
        })
    }

    pub fn build_event_mesh_cloud_event<T>(
        message: T,
        client_config: &EventMeshGrpcClientConfig,
    ) -> Option<PbCloudEvent>
    where
        T: Any,
    {
        let message_any = &message as &dyn Any;

        if let Some(em_message) = message_any.downcast_ref::<EventMeshMessage>() {
            return Some(Self::switch_event_mesh_message_2_event_mesh_cloud_event(
                em_message,
                client_config,
                EventMeshProtocolType::EventMeshMessage,
            ));
        }
        if let Some(cloud_event) = message_any.downcast_ref::<Event>() {
            return Some(Self::switch_cloud_event_2_event_mesh_cloud_event(
                cloud_event,
                client_config,
                EventMeshProtocolType::CloudEvents,
            ));
        }

        None
    }

    pub fn switch_event_mesh_message_2_event_mesh_cloud_event(
        message: &EventMeshMessage,
        client_config: &EventMeshGrpcClientConfig,
        protocol_type: EventMeshProtocolType,
    ) -> PbCloudEvent {
        let mut attribute_value_map =
            Self::build_common_cloud_event_attributes(client_config, protocol_type);
        let ttl = message
            .get_prop(ProtocolKey::TTL)
            .cloned()
            .unwrap_or_else(|| DEFAULT_EVENTMESH_MESSAGE_TTL.to_string());
        let seq_num = message
            .biz_seq_no
            .clone()
            .unwrap_or_else(|| RandomStringUtils::generate_num(30));
        let unique_id = message
            .unique_id
            .clone()
            .unwrap_or_else(|| RandomStringUtils::generate_num(30));
        attribute_value_map
            .entry(ProtocolKey::DATA_CONTENT_TYPE.to_string())
            .or_insert_with(|| PbCloudEventAttributeValue {
                attr: Some(PbAttr::CeString(DataContentType::TEXT_PLAIN.to_string())),
            });

        attribute_value_map.insert(
            ProtocolKey::TTL.to_string(),
            PbCloudEventAttributeValue {
                attr: Some(PbAttr::CeString(ttl.to_string())),
            },
        );
        attribute_value_map.insert(
            ProtocolKey::SEQ_NUM.to_string(),
            PbCloudEventAttributeValue {
                attr: Some(PbAttr::CeString(seq_num.to_string())),
            },
        );

        attribute_value_map.insert(
            ProtocolKey::SEQ_NUM.to_string(),
            PbCloudEventAttributeValue {
                attr: Some(PbAttr::CeString(seq_num.to_string())),
            },
        );

        attribute_value_map.insert(
            ProtocolKey::PROTOCOL_DESC.to_string(),
            PbCloudEventAttributeValue {
                attr: Some(PbAttr::CeString(
                    ProtocolKey::PROTOCOL_DESC_GRPC_CLOUD_EVENT.to_string(),
                )),
            },
        );

        attribute_value_map.insert(
            ProtocolKey::UNIQUE_ID.to_string(),
            PbCloudEventAttributeValue {
                attr: Some(PbAttr::CeString(unique_id.to_string())),
            },
        );
        attribute_value_map.insert(
            ProtocolKey::PRODUCERGROUP.to_string(),
            PbCloudEventAttributeValue {
                attr: Some(
```

### Core Architecture Module: `eventmesh-sdks/eventmesh-sdk-rust/src/common/random_string_util.rs`
```
/*
 * Licensed to the Apache Software Foundation (ASF) under one or more
 * contributor license agreements.  See the NOTICE file distributed with
 * this work for additional information regarding copyright ownership.
 * The ASF licenses this file to You under the Apache License, Version 2.0
 * (the "License"); you may not use this file except in compliance with
 * the License.  You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
use rand::distributions::Alphanumeric;
use rand::Rng;
use std::iter;
use uuid;

pub struct RandomStringUtils;

impl RandomStringUtils {
    /// Generate a random alphanumeric string.
    ///
    /// Generate a random string with given length, containing alphanumeric characters.
    ///
    /// # Arguments
    ///
    /// * `length` - The length of generated string.
    ///
    /// # Returns
    ///
    /// The randomly generated string.
    pub fn generate_num(length: usize) -> String {
        let random_string = iter::repeat(())
            .map(|()| rand::thread_rng().sample(Alphanumeric) as char)
            .take(length)
            .collect();
        random_string
    }

    /// Generate a random UUID string.
    ///
    /// # Returns
    ///
    /// The randomly generated UUID string.
    pub fn generate_uuid() -> String {
        let uuid = uuid::Uuid::new_v4();
        uuid.to_string()
    }
}

```

### Core Architecture Module: `eventmesh-sdks/eventmesh-sdk-c/examples/demo.c`
```
// Licensed to the Apache Software Foundation (ASF) under one or more
// contributor license agreements.  See the NOTICE file distributed with
// this work for additional information regarding copyright ownership.
// The ASF licenses this file to You under the Apache License, Version 2.0
// (the "License"); you may not use this file except in compliance with
// the License.  You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

#include <stdio.h>
#include <string.h>
#include <errno.h>
#include <unistd.h>
#include <stddef.h>
#include <sys/un.h>
#include <sys/socket.h>
#include <sys/types.h>
#include <signal.h>
#include <sys/wait.h>
#include <pthread.h>

#include "rmb_sub.h"
#include "rmb_pub.h"
#include "rmb_msg.h"
#include "rmb_udp.h"
#include "rmb_cfg.h"
#include "rmb_log.h"
#include "rmb_errno.h"

#define LOG_PRINT(loglevel,fmt, args...) {log_print(loglevel, "[%s:%d(%s)]:     "fmt"", __FILE__, __LINE__, __FUNCTION__, ## args);}

#define UNIX_DOMAIN "unix.domain"

typedef struct tMessage
{
  int type;                     //0:pub 1:sub
  pid_t pid;
  unsigned int process_num;
  unsigned int process_status;
  unsigned int has_send;
  unsigned int send_msg_num;
  unsigned int recv_msg_num;
} tMessage;

#define MAX_MSG_LEN (1024*1024*3+1)

static const char *version_test = "RMB_C_API_V2.2.0";

static const char *send_msg = "pubSendMsg";

pthread_mutex_t test_mutex;

StRmbSub *pRmbSub;
StRmbPub *pRmbPub;

static char StatLogLevel[6][10] =
  { "FATAL", "ERROR", "WARN ", "INFO", "DEBUG", "ALL" };

int log_print (int logLevel, const char *format, ...)
{
  va_list ap;
  struct timeval stLogTv;

  va_start (ap, format);
  gettimeofday (&stLogTv, NULL);
  fprintf (stdout, "[%s][%s %03d][%d]", StatLogLevel[logLevel],
           RmbGetDateTimeStr ((const time_t *) &(stLogTv.tv_sec)),
           (int) ((stLogTv.tv_usec) / 1000), getpid ());
  //fprintf(stdout, "[%s][%d]", StatLogLevel[logLevel],getpid());
  vfprintf (stdout, format, ap);
  va_end (ap);
  fprintf (stdout, "\n");

  return 0;
}

void printfUsage (const char *name)
{
  printf ("%s: version:%s\n\n", name, version_test);

  printf ("%s: sub server端(非广播)\n", name);
  printf
    ("	%s sub sleep_time log_control process_nums topic1 topic2 ...\n",
     name);
  printf
    ("	sleep_time:睡眠时间，通常为0, log_control:测试内容大小时使用，1：打印，其他值为不打印  process_nums:进程数量，最小为1\n");
  printf ("\n");

  printf ("%s: sub server端(广播)\n", name);
  printf
    ("	%s sub_broadcast process_nums log_control topic1 topic2 ...\n", name);
  printf ("\n");

  printf
    ("%s: pub client端(RR同步消息/单播/多播/广播消息发送):\n",
     name);
  printf
    ("	%s pub pthread_nums log_control msg_nums msg_len ttl_time sleep_time topic1 topic2 ...\n",
     name);
  printf
    ("	pthread_nums:线程数量，最小为1, log_control:测试内容大小时使用，1：打印，其他值为不打印 msg_nums:每个线程发送消息数量 msg:消息内容 msg_len：消息内容大小\n");
  printf ("\n");

  printf ("%s: pub端(RR异步):\n", name);
  printf
    ("	%s rr_async_pub process_nums log_control msg_nums msg_len sleep_time topic\n",
     name);
  printf
    ("	process_nums:进程数量，最小为1, msg_nums：每个进程发送消息数量  msg:消息内容\n");
  printf ("\n");

  printf ("////////////////////////////////////////////////////////\n");

  exit (0);
}

typedef struct StDemoArgv
{
  //建议字段
  StRmbPub *pRmbPub;
  StRmbSub *pRmbSub;
  StRmbMsg *pReceiveMsg;
  StRmbMsg *pReplyMsg;
  //其他字段
  unsigned int uiLog;
  unsigned long ulMsgTotal;
  unsigned int uiSleepTime;
  unsigned int uiLogServer;
  unsigned int uiFlag;
} StDemoArgv;

typedef struct tThreadArgs
{
  StRmbPub *pRmbPub;
  enum EVENT_OR_SERVICE_CALL event_or_service;
  unsigned int times;
  int iContent;
  char cDcn[100];
  char cServiceId[100];
  char cSenaId[100];
  ///////////////
  unsigned long ulMsgSucc;
  ///////////////
  int iLogNum;
  unsigned long ttl;
  const char *pMsg;
} tThreadArgs;

/**
 * return value:
 * 		0: success
 * 		1: topic check failed
 * 		<0: send error
 */
int pubOwnMessage (StRmbPub * pRmbPub, int iEventOrService,
                   unsigned long ttl_time, const char *cDcn,
                   const char *cServiceId, const char *cSenaId,
                   unsigned int log_control, const char *strMsg)
{
  int iRet = 0;
  StRmbMsg *pSendMsg = rmb_msg_malloc ();
  rmb_msg_clear (pSendMsg);
  static unsigned int uiSeq = 1;
  struct timeval tv;
  gettimeofday (&tv, NULL);
  unsigned long ulNowTime = tv.tv_sec * 1000 + tv.tv_usec / 1000;
  char cSeqNo[33];
  snprintf (cSeqNo, sizeof (cSeqNo), "%013lu%019u", ulNowTime, uiSeq++);
//      rmb_msg_set_bizSeqNo(pSendMsg, "12345678901234567890123456789012");
  rmb_msg_set_bizSeqNo (pSendMsg, cSeqNo);
//      rmb_msg_set_consumerSeqNo(pSendMsg, "22222678901234567890123456799999");
  rmb_msg_set_consumerSeqNo (pSendMsg, cSeqNo);
  rmb_msg_set_orgSysId (pSendMsg, "9999");
  //set ttl, millisecond(hao s)
//      printf("ttl = %lu\n", ttl_time);
  if (ttl_time > 0)
  {
    rmb_msg_set_live_time (pSendMsg, ttl_time);
  }
  if (iEventOrService == 0)
  {
    iRet =
      rmb_msg_set_dest (pSendMsg, RMB_DEST_TOPIC, cDcn, RMB_EVENT_CALL,
                        cServiceId, cSenaId);
  }
  else
  {
    iRet =
      rmb_msg_set_dest (pSendMsg, RMB_DEST_TOPIC, cDcn, RMB_SERVICE_CALL,
                        cServiceId, cSenaId);
  }
/*	if (iRet < 0)
		return 1;*/

  rmb_msg_set_content (pSendMsg, strMsg, strlen (strMsg));
  char appHeader[100] = "{}";
  rmb_msg_set_app_header (pSendMsg, appHeader, strlen (appHeader));

  if (iEventOrService == 0)
  {
    iRet = rmb_pub_send_msg (pRmbPub, pSendMsg);
    if (log_control & 2)
    {
      if (iRet == 0)
      {
        LOG_PRINT (RMB_LOG_INFO, "send msg=%s OK", pSendMsg->cContent);
      }
      else
      {
        LOG_PRINT (RMB_LOG_ERROR, "rmb_pub_send_msg error!iRet = %d", iRet);
      }
    }
  }
  else
  {
    StRmbMsg *pReceiveMsg = rmb_msg_malloc ();
    iRet = rmb_pub_send_and_receive (pRmbPub, pSendMsg, pReceiveMsg, 50000);
    if (iRet == 0)
    {
      char receiveBuf[MAX_MSG_LEN];
      unsigned int receiveLen = sizeof (receiveBuf);
      rmb_msg_get_content (pReceiveMsg, receiveBuf, &receiveLen);

      if (log_control == 1)
      {
        LOG_PRINT (RMB_LOG_INFO, "receive reply:len=%u, %s", receiveLen,
                   receiveBuf);
      }
    }
    else
    {
      LOG_PRINT (RMB_LOG_INFO,
                 "rmb_pub_send_and_receive error!iRet = %d,msg=%s", iRet,
                 strMsg);
    }

    //sleep(1);
    rmb_msg_free (pReceiveMsg);
  }

  rmb_msg_free (pSendMsg);
  return iRet;
}

//////////////////////////////////////////////////

int pub_message (StRmbPub * pRmbPub, int iEventOrService, int first_msg_nums,
                 int second_msg_nums, const char *cDcn,
                 const char *cServiceId, const char *cSenaId)
{
  int iRet = 0;
  StRmbMsg *pSendMsg = rmb_msg_malloc ();

  rmb_msg_set_bizSeqNo (pSendMsg, "12345678901234567890123456789012");
  rmb_msg_set_consumerSeqNo (pSendMsg, "22222678901234567890123456799999");
  rmb_msg_set_orgSysId (pSendMsg, "9999");
  if (iEventOrService == 0)
  {
    rmb_msg_set_dest (pSendMsg, RMB_DEST_TOPIC, cDcn, RMB_EVENT_CALL,
                      cServiceId, cSenaId);
  }
  else
  {
    rmb_msg_set_dest (pSendMsg, RMB_DEST_TOPIC, cDcn, RMB_SERVICE_CALL,
                      cServiceId, cSenaId);
  }
  rmb_msg_set_content (pSendMsg, send_msg, strlen (send_msg));
  char appHeader[100] = "{}";
  rmb_msg_set_app_header (pSendMsg, appHeader, strlen (appHeader));

  unsigned long ulNowTime = 0;
  unsigned long ulSleepTime = 0;
  struct timeval tv;

  if (iEventOrService == 0)
  {
    gettimeofday (&tv, NULL);
    ulNowTime = tv.tv_sec * 1000000 + tv.tv_usec;
    int i;
    for (i = 0; i < first_msg_nums; i++)
    {
      iRet = rmb_pub_send_msg (pRmbPub, pSendMsg);
#ifdef DEBUG
      if (iRet == 0)
      {
        LOG_PRINT (RMB_LOG_INFO, "send msg=%s OK", pSendMsg->cContent);
      }
      else
      {
        LOG_PRINT (RMB_LOG_ERROR, "rmb_pub_send_msg error!iRet = %d", iRet);
      }
#endif
    }

    gettimeofday (&tv, NULL);
    ulSleepTime = tv.tv_sec * 1000000 + tv.tv_usec - ulNowTime;
    printf ("ulSleepTime = %lu\n", ulSleepTime);
    if (ulSleepTime < 1000000)
      usleep (ulSleepTime);

    for (i = 0; i < second_msg_nums; i++)
    {
      iRet = rmb_pub_send_msg (pRmbPub, pSendMsg);
#ifdef DEBUG
      if (iRet == 0)
      {
        LOG_PRINT (RMB_LOG_INFO, "send msg=%s OK", pSendMsg->cContent);
      }
      else
      {
        LOG_PRINT (RMB_LOG_ERROR, "rmb_pub_send_msg error!iRet = %d", iRet);
      }
#endif
    }
  }
  else
  {
    StRmbMsg *pReceiveMsg = rmb_msg_malloc ();
    gettimeofday (&tv, NULL);
    ulNowTime = tv.tv_sec * 1000000 + tv.tv_usec;
    int i;
    for (i = 0; i < first_msg_nums; i++)
    {
      iRet = rmb_pub_send_and_receive (pRmbPub, pSendMsg, pReceiveMsg, 5000);
      if (iRet == 0)
      {
        char receiveBuf[1024];
        unsigned int receiveLen = sizeof (receiveBuf);
        rmb_msg_get_content (pReceiveMsg, receiveBuf, &receiveLen);
#ifdef DEBUG
        LOG_PRINT (RMB_LOG_INFO, "receive reply pkg=%s", receiveBuf);
      }
      else
      {
        LOG_PRINT (RMB_LOG_ERROR,
                   "rmb_pub_send_and_receive error!iRet = %d,msg=%s", iRet,
                   strMsg);
      }
#else
      }
#endif
    }
    gettimeofday (&tv, NULL);
    ulSleepTime = tv.tv_sec * 1000000 + tv.tv_usec - ulNowTime;
    printf ("ulSleepTime = %lu\n", ulSleepTime);
    if (ulSleepTime < 1000000)
      usleep (ulSleepTime);

    for (i = 0; i < second_msg_nums; i++)
    {
      iRet = rmb_pub_send_and_receive (pRmbPub, pSendMsg, pReceiveMsg, 5000);
      if (iRet == 0)
      {
        char receiveBuf[1024];
        unsigned int receive
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #5459** (2026-12-06): **[Bug] TenantQuotaManager leaks per-key usage, allows negative gauges and double release**
  *Symptoms*: ### Search before asking  - [x] I searched existing issues and found no issue covering this specific gap. #5304 introduced `TenantQuotaManager` and #5358 added `QuotaHandle` for paired release, but neither addresses the accounting edge cases below.  ### Environment  Other — source review of `develop` at `5bad4e5`.  ### EventMesh version  Other — `develop` (`5bad4e5`).  ### What happened  `TenantQuotaManager` has four accounting problems that together make the quota layer bypassable and a memory-growth vector.  1. **The per-key usage map grows without bound.** `tryAcquire` does `usage.computeIfAbsent(quotaKey, k -> new Usage())` and nothing ever removes an entry except the explicit `remove(quotaKey)`, which no production caller invokes. `quotaKey` defaults to `tenantId`, else `clientId`, else `"anonymous"` — and `clientId` is caller-supplied on the subscribe/poll/ack paths. A caller can therefore mint an unbounded number of `Usage` objects (each with four `AtomicLong`s plus a `volatile long`) by varying `clientId`, and the map never shrinks. This is the same unbounded-retention shape as the in-memory storage plugin, but on an authentication-adjacent path, so it is reachable pre-authorization.  2. **`release` can drive a gauge negative, which raises the effective limit.** `release` performs a bare `addAndGet(-units)` with no floor and no check that the key ever acquired anything:     ```java    Usage u = usage.get(quotaKey);    if (u == null) { return; }    ...    u.connections

- **Issue #5458** (2026-12-06): **[Bug] Bound HTTP request bodies instead of trusting the Content-Length header**
  *Symptoms*: ### Search before asking  - [x] I searched existing issues and found no issue covering this specific gap. The `MAX_MESSAGE_SIZE` guard exists but only inspects the `Content-Length` header on one endpoint.  ### Environment  Other — source review of `develop` at `5bad4e5`.  ### EventMesh version  Other — `develop` (`5bad4e5`).  ### What happened  `UniHttpServer` bounds the publish payload with a header check, not with the read itself:  ```java String contentLength = exchange.getRequestHeaders().getFirst("Content-Length"); if (contentLength != null) {     try {         if (Long.parseLong(contentLength) > MAX_MESSAGE_SIZE) { /* 413 */ }     } catch (NumberFormatException ignored) { /* proceed */ } } ... byte[] body = readAll(exchange); ```  and  ```java private byte[] readAll(HttpExchange exchange) throws IOException {     return exchange.getRequestBody().readAllBytes(); } ```  `readAllBytes()` has no cap, so the limit is advisory only:  1. **Chunked encoding bypasses it.** A request with `Transfer-Encoding: chunked` carries no `Content-Length`, the check is skipped entirely, and the body is read into a single `byte[]` of unbounded size. 2. **A malformed `Content-Length` bypasses it.** `NumberFormatException` is swallowed and the request proceeds to an unbounded read. 3. **A lying `Content-Length` bypasses it.** The declared value is never compared against the number of bytes actually read. 4. **`publishBatch` has no check at all.** It calls `readAll(exchange)` and then `mapper.r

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

### Incident Patch 1: `8676b96f` (2026-12-06)
**Commit Message**: [ISSUE #5459] Fix TenantQuotaManager accounting and QuotaHandle idempotency (#5467)

Four defects made the quota layer bypassable and a memory-growth vector: the
per-key usage map was only ever added to (and quotaKey falls back to a
caller-supplied clientId), release() subtracted without a floor so a double or
oversized release drove the gauge negative and raised the effective limit,
QuotaHandle.close() used a non-volatile check-then-set so concurrent closers
released twice, and the throughput window reset raced with concurrent
increments so a late reset could wipe units charged in the new window.

Evict accounting for keys that hold nothing and have been idle past idleTtlMs
(default 10 minutes), and hard-cap the map at maxTrackedKeys (default 100000)
without ever evicting the key being accounted for. clampRelease() subtracts at
most what the counter holds, and non-positive unit counts are rejected on
acquire and ignored on release. The window reset and the increment now happen
under the same lock. QuotaHandle.close() uses an AtomicBoolean so it releases
exactly once even from many threads, and SecurityGate.release ignores
non-positive unit counts.

Fixes #5459

**File**: `eventmesh-runtime/src/main/java/org/apache/eventmesh/runtime/security/gate/QuotaHandle.java` (modified, +8/-4)
```diff
@@ -17,6 +17,8 @@
 
 package org.apache.eventmesh.runtime.security.gate;
 
+import java.util.concurrent.atomic.AtomicBoolean;
+
 /**
  * Paired release handle for a quota acquisition (issue #5358 / plan #5354 Phase 0).
  *
@@ -37,7 +39,8 @@ public final class QuotaHandle implements AutoCloseable {
     private final QuotaManager.Resource resource;
     private final long units;
     private final boolean releasable;
-    private boolean closed;
+    /** #5459: idempotent under concurrency — a plain boolean let two threads release twice. */
+    private final AtomicBoolean closed = new AtomicBoolean();
 
     QuotaHandle(QuotaManager manager, String quotaKey, QuotaManager.Resource resource,
                 long units, boolean releasable) {
@@ -59,11 +62,12 @@ public QuotaManager.Resource resource() {
      */
     @Override
     public void close() {
-        if (closed || !releasable) {
-            closed = true;
+        if (!closed.compareAndSet(false, true)) {
+            return;
+        }
+        if (!releasable) {
             return;
         }
-        closed = true;
         manager.release(quotaKey, resource, units);
     }
 }
```

**File**: `eventmesh-runtime/src/main/java/org/apache/eventmesh/runtime/security/gate/SecurityGate.java` (modified, +12/-1)
```diff
@@ -109,8 +109,19 @@ public GateDecision check(RequestContext context, EventMeshFrame frame) {
         return GateDecision.allowed();
     }
 
-    /** Release a previously-charged unit (connection closed, subscription removed, backlog drained). */
+    /**
+     * Release a previously-charged unit (connection closed, subscription removed, backlog drained).
+     *
+     * <p>#5459: prefer the {@link QuotaHandle} returned by {@link #acquire} — it is idempotent and
+     * releases exactly once. This method is the escape hatch for callers that cannot hold a
+     * handle; it ignores non-positive unit counts so a bad value cannot inflate the effective
+     * limit, and {@link TenantQuotaManager} clamps the gauge at zero so a double release is
+     * harmless.</p>
+     */
     public void release(RequestContext context, long units) {
+        if (units <= 0) {
+            return;
+        }
         quotaManager.release(context.getQuotaKey(), resourceFor(context), units);
     }
 
```

**File**: `eventmesh-runtime/src/main/java/org/apache/eventmesh/runtime/security/gate/TenantQuotaManager.java` (modified, +122/-12)
```diff
@@ -19,6 +19,7 @@
 
 import org.apache.eventmesh.runtime.security.gate.QuotaManager.Resource;
 
+import java.util.Iterator;
 import java.util.Map;
 import java.util.Objects;
 import java.util.concurrent.ConcurrentHashMap;
@@ -33,15 +34,35 @@
  * acquire after the window rolls. CONNECTIONS / SUBSCRIPTIONS / BACKLOG are gauge-style —
  * acquire/release must be paired or the usage leaks.</p>
  *
- * <p>Thread-safe; hot path is a single {@link AtomicLong#incrementAndGet} + compare.</p>
+ * <h2>Accounting guarantees (issue #5459)</h2>
+ * <ul>
+ *   <li><b>No unbounded key growth.</b> Entries idle for {@code idleTtlMs} (default 10 minutes)
+ *       are evicted, and the map is capped at {@code maxTrackedKeys} (default 100000); a caller
+ *       cannot mint an unbounded number of {@code Usage} objects by varying its
+ *       {@code clientId}.</li>
+ *   <li><b>No negative gauges.</b> {@link #release} clamps at zero and never releases more than
+ *       the key currently holds, so a double or oversized release cannot inflate the effective
+ *       limit.</li>
+ *   <li><b>Atomic window rollover.</b> The reset and the increment happen under the same lock,
+ *       so units charged in the new window cannot be wiped by a late reset.</li>
+ * </ul>
+ *
+ * <p>Thread-safe.</p>
  */
 public final class TenantQuotaManager implements QuotaManager {
 
+    /** Default idle time after which a key's accounting is dropped. */
+    public static final long DEFAULT_IDLE_TTL_MS = 10 * 60 * 1000L;
+    /** Default cap on tracked keys. */
+    public static final int DEFAULT_MAX_TRACKED_KEYS = 100_000;
+
     private final long maxConnections;
     private final long maxSubscriptions;
     private final long maxThroughputPerWindow;
     private final long maxBacklog;
     private final long windowMs;
+    private final long idleTtlMs;
+    private final int maxTrackedKeys;
 
     private final ConcurrentHashMap<String, Usage> usage = new ConcurrentHashMap<>();
 
@@ -50,37 +71,60 @@ private static final class Usage {
         final AtomicLong connections = new AtomicLong();
         final AtomicLong subscriptions = new AtomicLong();
         final AtomicLong backlog = new AtomicLong();
-        volatile long windowStart = System.currentTimeMillis();
         final AtomicLong throughput = new AtomicLong();
+        volatile long windowStart = System.currentTimeMillis();
+        volatile long lastTouched = System.currentTimeMillis();
 
-        void rollWindow(long windowMs) {
-            long now = System.currentTimeMillis();
+        synchronized void rollWindow(long windowMs, long now) {
             if (now - windowStart >= windowMs) {
                 throughput.set(0);
                 windowStart = now;
             }
         }
+
+        boolean isIdle(long cutoff) {
+            return lastTouched < cutoff
+                && connections.get() == 0
+                && subscriptions.get() == 0
+                && backlog.get() == 0;
+        }
     }
 
     public TenantQuotaManager(long maxConnections, long maxSubscriptions,
                               long maxThroughputPerWindow, long maxBacklog, long windowMs) {
+        this(maxConnections, maxSubscriptions, maxThroughputPerWindow, maxBacklog, windowMs,
+            DEFAULT_IDLE_TTL_MS, DEFAULT_MAX_TRACKED_KEYS);
+    }
+
+    public TenantQuotaManager(long maxConnections, long maxSubscriptions,
+                              long maxThroughputPerWindow, long maxBacklog, long windowMs,
+                              long idleTtlMs, int maxTrackedKeys) {
         this.maxConnections = maxConnections;
         this.maxSubscriptions = maxSubscriptions;
         this.maxThroughputPerWindow = maxThroughputPerWindow;
         this.maxBacklog = maxBacklog;
         this.windowMs = windowMs;
+        this.idleTtlMs = idleTtlMs;
+        this.maxTrackedKeys = Math.max(1, maxTrackedKeys);
     }
 
     @Override
     public boolean tryAcquire(String quotaKey, Resource resource, long units) {
         Objects.requireNonNull(quotaKey, "quotaKey");
+        if (units <= 0) {
+            throw new IllegalArgumentException("units must be positive, got " + units);
+        }
+        long now = System.currentTimeMillis();
+        evictIdleKeys(now);
         Usage u = usage.computeIfAbsent(quotaKey, k -> new Usage());
+        enforceKeyCap(quotaKey);
+        u.lastTouched = now;
         switch (resource) {
             case CONNECTIONS:
-                return u.connections.incrementAndGet() <= maxConnections
+                return u.connections.addAndGet(units) <= maxConnections
                     || rollback(u.connections, units);
             case SUBSCRIPTIONS:
-                return u.subscriptions.incrementAndGet() <= maxSubscriptions
+                return u.subscriptions.addAndGet(units) <= maxSubscriptions
                     || rollback(u.subscriptions, units);
             case BACKLOG:
                 long backlog = u.backlog.addAndGet(units);
@@ -91,1
```

**File**: `eventmesh-runtime/src/test/java/org/apache/eventmesh/runtime/security/gate/TenantQuotaManagerAccountingTest.java` (added, +176/-0)
```diff
@@ -0,0 +1,176 @@
+/*
+ * Licensed to the Apache Software Foundation (ASF) under one or more
+ * contributor license agreements.  See the NOTICE file distributed with
+ * this work for additional information regarding copyright ownership.
+ * The ASF licenses this file to You under the Apache License, Version 2.0
+ * (the "License"); you may not use this file except in compliance with
+ * the License.  You may obtain a copy of the License at
+ *
+ *     http://www.apache.org/licenses/LICENSE-2.0
+ *
+ * Unless required by applicable law or agreed to in writing, software
+ * distributed under the License is distributed on an "AS IS" BASIS,
+ * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+ * See the License for the specific language governing permissions and
+ * limitations under the License.
+ */
+
+package org.apache.eventmesh.runtime.security.gate;
+
+import static org.junit.jupiter.api.Assertions.assertEquals;
+import static org.junit.jupiter.api.Assertions.assertFalse;
+import static org.junit.jupiter.api.Assertions.assertThrows;
+import static org.junit.jupiter.api.Assertions.assertTrue;
+
+import org.apache.eventmesh.runtime.security.FilterChain;
+import org.apache.eventmesh.runtime.security.gate.QuotaManager.Resource;
+
+import java.util.ArrayList;
+import java.util.List;
+import java.util.concurrent.CountDownLatch;
+import java.util.concurrent.TimeUnit;
+
+import org.junit.jupiter.api.Test;
+
+/**
+ * Issue #5459: quota accounting must not grow without bound, must not go negative, must release
+ * exactly once under concurrency, and must not lose units across a window rollover.
+ */
+class TenantQuotaManagerAccountingTest {
+
+    private static TenantQuotaManager manager(long maxBacklog, long windowMs, long idleTtlMs, int maxKeys) {
+        return new TenantQuotaManager(100, 100, 100, maxBacklog, windowMs, idleTtlMs, maxKeys);
+    }
+
+    @Test
+    void releaseCannotDriveAGaugeNegative() {
+        TenantQuotaManager quota = manager(5, 60_000, 0, 1000);
+        assertTrue(quota.tryAcquire("k", Resource.BACKLOG, 1));
+
+        // A double / oversized release must not push the gauge below zero.
+        quota.release("k", Resource.BACKLOG, 100);
+        quota.release("k", Resource.BACKLOG, 1);
+
+        assertEquals(0, quota.currentUsage("k", Resource.BACKLOG), "the gauge must clamp at zero");
+        // A negative gauge would have allowed maxBacklog + |negative| acquisitions.
+        for (int i = 0; i < 5; i++) {
+            assertTrue(quota.tryAcquire("k", Resource.BACKLOG, 1), "acquisition " + i + " must fit in the limit");
+        }
+        assertFalse(quota.tryAcquire("k", Resource.BACKLOG, 1), "the limit must still hold");
+    }
+
+    @Test
+    void nonPositiveUnitsAreRejected() {
+        TenantQuotaManager quota = manager(5, 60_000, 0, 1000);
+        assertThrows(IllegalArgumentException.class, () -> quota.tryAcquire("k", Resource.BACKLOG, 0));
+        assertThrows(IllegalArgumentException.class, () -> quota.tryAcquire("k", Resource.BACKLOG, -1));
+        // A negative release must be ignored rather than inflating the gauge.
+        quota.release("k", Resource.BACKLOG, -5);
+        assertEquals(0, quota.currentUsage("k", Resource.BACKLOG));
+    }
+
+    @Test
+    void idleKeysAreEvicted() throws Exception {
+        TenantQuotaManager quota = manager(100, 60_000, 20L, 1000);
+        for (int i = 0; i < 50; i++) {
+            quota.tryAcquire("key-" + i, Resource.THROUGHPUT, 1);
+            quota.release("key-" + i, Resource.THROUGHPUT, 1);
+        }
+        assertEquals(50, quota.trackedKeys(), "fresh keys must be tracked");
+
+        Thread.sleep(40L);
+        quota.tryAcquire("fresh", Resource.THROUGHPUT, 1);
+
+        assertTrue(quota.trackedKeys() <= 2,
+            "idle keys must be evicted, tracked=" + quota.trackedKeys());
+    }
+
+    @Test
+    void trackedKeysAreCapped() {
+        TenantQuotaManager quota = manager(100, 60_000, 0, 10);
+        for (int i = 0; i < 500; i++) {
+            quota.tryAcquire("key-" + i, Resource.THROUGHPUT, 1);
+        }
+        assertTrue(quota.trackedKeys() <= 10,
+            "the map must be capped so a caller cannot mint unbounded Usage objects, tracked="
+                + quota.trackedKeys());
+    }
+
+    @Test
+    void activeKeysAreNotEvicted() throws Exception {
+        TenantQuotaManager quota = manager(100, 60_000, 20L, 1000);
+        quota.tryAcquire("busy", Resource.BACKLOG, 3);
+        Thread.sleep(40L);
+        quota.tryAcquire("other", Resource.THROUGHPUT, 1);
+
+        assertEquals(3, quota.currentUsage("busy", Resource.BACKLOG),
+            "a key that still holds gauge units must not be evicted");
+    }
+
+    @Test
+    void throughputWindowRolloverDoesNotLoseUnits() throws Exception {
+        // 1 unit per 60ms window: a reset must not wipe units charged in the new window.
+        TenantQuotaManager quota = new TenantQuotaManager(100, 100, 1, 100, 60L, 0, 1
```

---

### Incident Patch 2: `5182b2b7` (2026-12-06)
**Commit Message**: [ISSUE #5452] Install a SecurityGate from configuration in main() (#5473)

* [ISSUE #5452] Install a SecurityGate from configuration in main()

The runtime ships a complete ingress security stack (TokenAuthFilter, AclFilter,
SignatureVerifierFilter, FilterChain, SecurityGate, TenantQuotaManager,
AuditSink) but no production path ever constructed or installed any of it:
main() only forwarded a gate an embedder had injected, so a binary started
through main() served every endpoint with no authentication, no authorization,
no quota and no audit — while the security package documents 'fail-closed' and
the withSecurityGate javadoc claimed a fail-closed profile in main() that does
not exist. The A2A gateway also defaulted to an open plane when
-Deventmesh.a2a.token was unset ('off (open gateway)').

- New SecurityProfile builds the gate from configuration: eventmesh.security.mode
  (warn | required | disabled, default warn), .tokens (both raw and 'Bearer '
  spellings accepted), .acl.rules ('effect:principal:resource:action[:priority]'),
  .quota.* (TenantQuotaManager) and .audit (LoggingAuditSink).
- main() installs the profile on the traffic HTTP plane, the WebSocket plane and
  the co

**File**: `eventmesh-architecture-guard/src/main/java/org/apache/eventmesh/architecture/guard/ArchitectureRules.java` (modified, +6/-0)
```diff
@@ -226,10 +226,16 @@ public static JavaClasses loadProductionClasses() {
      * issue #5358). Any other production class calling the manager directly
      * bypasses the release-handle contract and reintroduces the leak class
      * where acquire has no guaranteed release.
+     *
+     * <p>#5452: {@code SecurityProfile} is the configuration composition root — it only
+     * constructs a {@code TenantQuotaManager} and hands it to {@code SecurityGate}; it never
+     * calls {@code tryAcquire/release}. Exempt that one package from the that()-clause so
+     * the gate can be built from {@code main()} without weakening the acquire/release rule.
      */
     public static ArchRule ruleQuotaManagerOnlyFromGate = noClasses()
             .that().resideInAPackage("org.apache.eventmesh..")
             .and().resideOutsideOfPackage("org.apache.eventmesh.runtime.security.gate..")
+            .and().resideOutsideOfPackage("org.apache.eventmesh.runtime.security")
             .should().dependOnClassesThat()
             .haveFullyQualifiedName("org.apache.eventmesh.runtime.security.gate.QuotaManager")
             .because("quota acquire/release must be paired through SecurityGate +"
```

**File**: `eventmesh-runtime/src/main/java/org/apache/eventmesh/runtime/boot/EventMeshApplication.java` (modified, +31/-8)
```diff
@@ -77,7 +77,7 @@ public class EventMeshApplication {
     private org.apache.eventmesh.runtime.session.Matchmaker matchmaker;
     private org.apache.eventmesh.runtime.session.SessionRouter sessionRouter;
 
-    /** #5381: install the SecurityGate on the traffic HTTP path (fail-closed profiles in main()). */
+    /** #5381 / #5452: install the SecurityGate on the traffic HTTP path. */
     public EventMeshApplication withSecurityGate(org.apache.eventmesh.runtime.security.gate.SecurityGate gate) {
         this.securityGate = gate;
         return this;
@@ -376,6 +376,10 @@ private void startupInternal() throws Exception {
             if (sslContext != null) {
                 wsServer.withTls(sslContext);
             }
+            // #5452: the WebSocket plane is an ingress path too — authenticate the handshake.
+            if (securityGate != null) {
+                wsServer.withSecurityGate(securityGate);
+            }
             wsBoundPort = wsServer.start(wsPort);
         }
         // #5405: optional A2A gateway plane, started after the core servers so the ingress
@@ -617,8 +621,22 @@ public static void main(String[] args) throws Exception {
         log.info("connector checkpoint store: {}", connectorOffsets.getClass().getSimpleName());
         // Dynamic connector scheduling (§8) — always on. InMemory defs/workers single-instance;
         // Nacos-shared across the cluster.
-        app.withConnectorScheduler(
-            new org.apache.eventmesh.runtime.connector.ConnectorScheduler(metaStore, 15_000L, 5_000L, System::currentTimeMillis));
+        org.apache.eventmesh.runtime.connector.ConnectorScheduler connectorScheduler =
+            new org.apache.eventmesh.runtime.connector.ConnectorScheduler(metaStore, 15_000L, 5_000L,
+                System::currentTimeMillis);
+        app.withConnectorScheduler(connectorScheduler);
+
+        // #5452: build the ingress security profile from configuration and install it on every
+        // ingress path. Before this, main() only forwarded a gate an embedder had injected, so a
+        // binary started here served every endpoint unauthenticated while the code and docs read as
+        // if it were protected.
+        org.apache.eventmesh.runtime.security.SecurityProfile security =
+            org.apache.eventmesh.runtime.security.SecurityProfile.fromSystemProperties();
+        if (security.isConfigured()) {
+            app.withSecurityGate(security.gate());
+            connectorScheduler.withSecurityGate(security.gate());
+        }
+        log.info("security profile: mode={} {}", security.mode(), security.summary());
 
         // Multi-instance coordination only when real Meta is configured.
         if (clustered) {
@@ -666,12 +684,18 @@ public static void main(String[] args) throws Exception {
         }
 
         // A2A gateway (optional, issue #5405): -Deventmesh.a2a.enabled=true, port 10108 by
-        // default, token via -Deventmesh.a2a.token (open gateway without it — dev mode).
+        // default. #5452: a token is now REQUIRED — an open task-submission plane is no longer a
+        // supported configuration.
         // Task store: local RocksDB under the same data dir by default; the Meta-backed store
         // (cluster-visible) when -Deventmesh.a2a.taskstore=meta and a real Meta is configured.
         if (Boolean.parseBoolean(System.getProperty("eventmesh.a2a.enabled", "false"))) {
             int a2aPort = Integer.getInteger("eventmesh.a2a.port", 10108);
             String a2aToken = System.getProperty("eventmesh.a2a.token", "");
+            if (a2aToken.isEmpty()) {
+                throw new IllegalStateException("eventmesh.a2a.enabled=true requires"
+                    + " -Deventmesh.a2a.token=<token>: the A2A gateway must not start as an open"
+                    + " task-submission plane");
+            }
             org.apache.eventmesh.runtime.state.TaskStore a2aTasks;
             if ("meta".equalsIgnoreCase(System.getProperty("eventmesh.a2a.taskstore", ""))
                     && metaStore != null && clustered) {
@@ -681,10 +705,9 @@ public static void main(String[] args) throws Exception {
                     + java.io.File.separator + "a2a-tasks";
                 a2aTasks = new org.apache.eventmesh.runtime.state.RocksDBTaskStore(a2aDataDir);
             }
-            app.withA2aGateway(a2aPort, a2aTasks, a2aToken.isEmpty() ? null : a2aToken);
-            log.info("A2A gateway enabled: port={} taskStore={} token={}",
-                a2aPort, a2aTasks.getClass().getSimpleName(),
-                a2aToken.isEmpty() ? "off (open gateway)" : "on");
+            app.withA2aGateway(a2aPort, a2aTasks, a2aToken);
+            log.info("A2A gateway enabled: port={} taskStore={} auth=bearer token",
+                a2aPort, a2aTasks.getClass().getSimpleName());
         }
 
         // v2 streaming sessions are NOT auto-wired here: the channel strategy is an explicit choice,
```

**File**: `eventmesh-runtime/src/main/java/org/apache/eventmesh/runtime/http/UniWsServer.java` (modified, +88/-11)
```diff
@@ -71,6 +71,7 @@ public class UniWsServer {
 
     private final UniIngressService ingress;
     private SSLContext sslContext;
+    private volatile org.apache.eventmesh.runtime.security.gate.SecurityGate securityGate;
     private EventLoopGroup boss;
     private EventLoopGroup worker;
     private Channel serverChannel;
@@ -85,6 +86,16 @@ public UniWsServer withTls(SSLContext sslContext) {
         return this;
     }
 
+    /**
+     * Install the ingress security gate (issue #5452). When set, every handshake is checked as a
+     * SUBSCRIBE operation before the WebSocket upgrade completes, so an unauthenticated client
+     * never gets a {@link WsConnection} or a pump over another subscriber's buffer.
+     */
+    public UniWsServer withSecurityGate(org.apache.eventmesh.runtime.security.gate.SecurityGate gate) {
+        this.securityGate = gate;
+        return this;
+    }
+
     /**
      * Bind to {@code port} (0 = auto-select) and start serving WS handshakes.
      *
@@ -111,6 +122,10 @@ protected void initChannel(SocketChannel ch) {
                     }
                     p.addLast(new HttpServerCodec());
                     p.addLast(new HttpObjectAggregator(65536));
+                    if (securityGate != null) {
+                        // #5452: authenticate before the upgrade, not after.
+                        p.addLast(new WsAuthHandler(securityGate));
+                    }
                     p.addLast(new WebSocketServerProtocolHandler(
                         io.netty.handler.codec.http.websocketx.WebSocketServerProtocolConfig.newBuilder()
                             .websocketPath(WS_PATH)
@@ -137,6 +152,67 @@ public void stop() {
         }
     }
 
+    /**
+     * Runs the security gate on the handshake request (#5452). A denied handshake gets a plain
+     * HTTP error response and the channel is closed — the upgrade never happens, so no
+     * {@link WsConnection} and no push pump are created.
+     */
+    private final class WsAuthHandler extends io.netty.channel.ChannelInboundHandlerAdapter {
+
+        private final org.apache.eventmesh.runtime.security.gate.SecurityGate gate;
+
+        WsAuthHandler(org.apache.eventmesh.runtime.security.gate.SecurityGate gate) {
+            this.gate = gate;
+        }
+
+        @Override
+        public void channelRead(ChannelHandlerContext ctx, Object msg) throws Exception {
+            if (msg instanceof io.netty.handler.codec.http.FullHttpRequest) {
+                io.netty.handler.codec.http.FullHttpRequest req =
+                    (io.netty.handler.codec.http.FullHttpRequest) msg;
+                org.apache.eventmesh.runtime.security.gate.GateDecision decision = check(req, ctx);
+                if (!decision.isAllowed()) {
+                    reject(ctx, req, decision.getRejectStatus(), decision.getReason());
+                    return;
+                }
+            }
+            ctx.fireChannelRead(msg);
+        }
+
+        private org.apache.eventmesh.runtime.security.gate.GateDecision check(
+            io.netty.handler.codec.http.FullHttpRequest req, ChannelHandlerContext ctx) {
+            String clientId = parseClientId(req.uri());
+            String credential = req.headers().get("Authorization");
+            String remote = ctx.channel().remoteAddress() instanceof InetSocketAddress
+                ? ((InetSocketAddress) ctx.channel().remoteAddress()).getAddress().getHostAddress() : null;
+            org.apache.eventmesh.runtime.security.gate.RequestContext rc =
+                org.apache.eventmesh.runtime.security.gate.RequestContext
+                    .builder(org.apache.eventmesh.runtime.security.gate.RequestContext.Operation.SUBSCRIBE)
+                    .clientId(clientId)
+                    .credential(credential)
+                    .remoteAddress(remote)
+                    .source("ws")
+                    .traceContext(java.util.Collections.emptyMap())
+                    .build();
+            return gate.check(rc, null);
+        }
+
+        private void reject(ChannelHandlerContext ctx,
+            io.netty.handler.codec.http.FullHttpRequest req, int status, String reason) {
+            byte[] body = ("{\"error\":\"" + (reason == null ? "denied" : reason.replace('"', '\'')) + "\"}")
+                .getBytes(StandardCharsets.UTF_8);
+            io.netty.handler.codec.http.FullHttpResponse response =
+                new io.netty.handler.codec.http.DefaultFullHttpResponse(
+                    io.netty.handler.codec.http.HttpVersion.HTTP_1_1,
+                    io.netty.handler.codec.http.HttpResponseStatus.valueOf(status),
+                    io.netty.buffer.Unpooled.wrappedBuffer(body));
+            response.headers().set(io.netty.handler.codec.http.HttpHeaderNames.CONTENT_TYPE, "application/json");
+            response.headers().setInt(io.netty.handler.codec.http.HttpHeaderNames.CONTENT_LENGTH, body.length);
+            ctx.writeAndFlush(response).addLis
```

**File**: `eventmesh-runtime/src/main/java/org/apache/eventmesh/runtime/security/SecurityProfile.java` (added, +219/-0)
```diff
@@ -0,0 +1,219 @@
+/*
+ * Licensed to the Apache Software Foundation (ASF) under one or more
+ * contributor license agreements.  See the NOTICE file distributed with
+ * this work for additional information regarding copyright ownership.
+ * The ASF licenses this file to You under the Apache License, Version 2.0
+ * (the "License"); you may not use this file except in compliance with
+ * the License.  You may obtain a copy of the License at
+ *
+ *     http://www.apache.org/licenses/LICENSE-2.0
+ *
+ * Unless required by applicable law or agreed to in writing, software
+ * distributed under the License is distributed on an "AS IS" BASIS,
+ * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+ * See the License for the specific language governing permissions and
+ * limitations under the License.
+ */
+
+package org.apache.eventmesh.runtime.security;
+
+import org.apache.eventmesh.runtime.security.gate.AuditSink;
+import org.apache.eventmesh.runtime.security.gate.LoggingAuditSink;
+import org.apache.eventmesh.runtime.security.gate.QuotaManager;
+import org.apache.eventmesh.runtime.security.gate.SecurityGate;
+import org.apache.eventmesh.runtime.security.gate.TenantQuotaManager;
+
+import java.util.ArrayList;
+import java.util.LinkedHashSet;
+import java.util.List;
+import java.util.Locale;
+import java.util.Properties;
+import java.util.Set;
+
+import lombok.extern.slf4j.Slf4j;
+
+/**
+ * Builds the ingress {@link SecurityGate} from configuration (issue #5452).
+ *
+ * <p>Before this class nothing in production ever constructed a gate: {@code main()} only
+ * forwarded one an embedder had injected, so a binary started through {@code main()} served every
+ * endpoint with no authentication, no authorization, no quota and no audit — while the surrounding
+ * code and docs read as if the runtime were protected.</p>
+ *
+ * <h2>Configuration</h2>
+ * <ul>
+ *   <li>{@code eventmesh.security.mode} — {@code warn} (default), {@code required} or
+ *       {@code disabled}. {@code warn} logs one prominent warning when no credential source is
+ *       configured; {@code required} refuses to start; {@code disabled} stays silent.</li>
+ *   <li>{@code eventmesh.security.tokens} — comma-separated accepted credentials. Both
+ *       {@code Authorization: <token>} and {@code Authorization: Bearer <token>} are accepted.</li>
+ *   <li>{@code eventmesh.security.acl.rules} — {@code ;}-separated
+ *       {@code effect:principal:resource:action[:priority]} rules, e.g.
+ *       {@code ALLOW:clientA:orders:PUBLISH;DENY:*:internal.*:ANY:100}. An empty rule set means
+ *       the ACL filter is not installed (token auth only).</li>
+ *   <li>{@code eventmesh.security.quota.enabled} + {@code .connections/.subscriptions/
+ *       .throughput/.backlog/.windowMs} — per-quota-key limits via {@link TenantQuotaManager}.</li>
+ *   <li>{@code eventmesh.security.audit} — {@code true} installs {@link LoggingAuditSink}.</li>
+ * </ul>
+ *
+ * <p>The default posture is documented, not silent: a single-tenant development instance keeps
+ * working, but a multi-tenant deployment must set {@code eventmesh.security.mode=required} (or at
+ * minimum configure tokens) — {@code required} turns "no credential source" into a startup
+ * failure.</p>
+ */
+@Slf4j
+public final class SecurityProfile {
+
+    /** How the runtime reacts to having no credential source configured. */
+    public enum Mode {
+        /** Log one prominent warning and serve unauthenticated (default — single-tenant dev). */
+        WARN,
+        /** Refuse to start when no credential source is configured (multi-tenant). */
+        REQUIRED,
+        /** Never install a gate and never warn (explicit opt-out). */
+        DISABLED
+    }
+
+    private final Mode mode;
+    private final SecurityGate gate;
+    private final String summary;
+
+    private SecurityProfile(Mode mode, SecurityGate gate, String summary) {
+        this.mode = mode;
+        this.gate = gate;
+        this.summary = summary;
+    }
+
+    public Mode mode() {
+        return mode;
+    }
+
+    /** The gate to install on every ingress path, or {@code null} when nothing is configured. */
+    public SecurityGate gate() {
+        return gate;
+    }
+
+    public boolean isConfigured() {
+        return gate != null;
+    }
+
+    public String summary() {
+        return summary;
+    }
+
+    /** Build from system properties. */
+    public static SecurityProfile fromSystemProperties() {
+        return from(System.getProperties());
+    }
+
+    /** Build from an explicit property set (tests). */
+    public static SecurityProfile from(Properties props) {
+        Mode mode = parseMode(props.getProperty("eventmesh.security.mode", "warn"));
+        if (mode == Mode.DISABLED) {
+            return new SecurityProfile(mode, null, "disabled (eventmesh.security.mode=disabled)");
+        }
+
+        Set<String> tokens = parseTokens(props.getProperty("eventmesh.security.t
```

**File**: `eventmesh-runtime/src/test/java/org/apache/eventmesh/runtime/it/SecurityProfileWiringIntegrationTest.java` (added, +180/-0)
```diff
@@ -0,0 +1,180 @@
+/*
+ * Licensed to the Apache Software Foundation (ASF) under one or more
+ * contributor license agreements.  See the NOTICE file distributed with
+ * this work for additional information regarding copyright ownership.
+ * The ASF licenses this file to You under the Apache License, Version 2.0
+ * (the "License"); you may not use this file except in compliance with
+ * the License.  You may obtain a copy of the License at
+ *
+ *     http://www.apache.org/licenses/LICENSE-2.0
+ *
+ * Unless required by applicable law or agreed to in writing, software
+ * distributed under the License is distributed on an "AS IS" BASIS,
+ * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+ * See the License for the specific language governing permissions and
+ * limitations under the License.
+ */
+
+package org.apache.eventmesh.runtime.it;
+
+import static org.junit.jupiter.api.Assertions.assertEquals;
+
+import org.apache.eventmesh.api.SendCallback;
+import org.apache.eventmesh.api.SendResult;
+import org.apache.eventmesh.api.storage.MeshStoragePlugin;
+import org.apache.eventmesh.common.wire.EventMeshFrame;
+import org.apache.eventmesh.runtime.admin.UniAdminService;
+import org.apache.eventmesh.runtime.boot.UniRuntime;
+import org.apache.eventmesh.runtime.http.UniHttpServer;
+import org.apache.eventmesh.runtime.offset.InMemoryOffsetStore;
+import org.apache.eventmesh.runtime.security.SecurityProfile;
+
+import java.io.IOException;
+import java.io.InputStream;
+import java.net.HttpURLConnection;
+import java.net.URI;
+import java.util.ArrayList;
+import java.util.List;
+import java.util.Properties;
+import java.util.Queue;
+import java.util.concurrent.ConcurrentHashMap;
+import java.util.concurrent.ConcurrentLinkedQueue;
+
+import org.junit.jupiter.api.AfterEach;
+import org.junit.jupiter.api.Test;
+
+import io.cloudevents.CloudEvent;
+import io.cloudevents.core.builder.CloudEventBuilder;
+import io.cloudevents.core.provider.EventFormatProvider;
+import io.cloudevents.jackson.JsonFormat;
+
+/**
+ * main()-equivalent wiring (issue #5452): the runtime installs the {@link SecurityProfile} gate on
+ * the traffic plane, so an unauthenticated publish and an unauthenticated poll are rejected.
+ */
+class SecurityProfileWiringIntegrationTest {
+
+    private UniRuntime runtime;
+    private UniHttpServer server;
+
+    @AfterEach
+    void tearDown() {
+        if (server != null) {
+            server.stop();
+        }
+        if (runtime != null) {
+            runtime.shutdown();
+        }
+    }
+
+    @Test
+    void unauthenticatedPublishAndPollAreRejected() throws Exception {
+        Properties props = new Properties();
+        props.setProperty("eventmesh.security.mode", "required");
+        props.setProperty("eventmesh.security.tokens", "s3cret");
+        SecurityProfile profile = SecurityProfile.from(props);
+
+        runtime = new UniRuntime(new InMemStorage(), new InMemoryOffsetStore(), 50L, 200L, 100, 500L);
+        runtime.start();
+        server = new UniHttpServer(runtime.ingress(), new UniAdminService(runtime.ingress()))
+            .withSecurityGate(profile.gate());
+        int port = server.start(0);
+
+        byte[] body = EventFormatProvider.getInstance().resolveFormat(JsonFormat.CONTENT_TYPE)
+            .serialize(CloudEventBuilder.v1().withId("e-1").withSource(URI.create("s")).withType("t").build());
+
+        assertEquals(401, publish(port, body, null), "unauthenticated publish must be rejected");
+        assertEquals(401, publish(port, body, "wrong-token"), "wrong credential must be rejected");
+        assertEquals(202, publish(port, body, "Bearer s3cret"), "authenticated publish is accepted");
+
+        assertEquals(401, poll(port, "victim", null), "unauthenticated poll must be rejected");
+        assertEquals(200, poll(port, "victim", "Bearer s3cret"), "authenticated poll is served");
+    }
+
+    private static int publish(int port, byte[] body, String auth) throws Exception {
+        HttpURLConnection conn = (HttpURLConnection) URI.create(
+            "http://127.0.0.1:" + port + "/events/publish?topic=orders").toURL().openConnection();
+        conn.setRequestMethod("POST");
+        conn.setDoOutput(true);
+        conn.setRequestProperty("Content-Type", "application/cloudevents+json");
+        if (auth != null) {
+            conn.setRequestProperty("Authorization", auth);
+        }
+        conn.getOutputStream().write(body);
+        int status = conn.getResponseCode();
+        drain(conn, status);
+        return status;
+    }
+
+    private static int poll(int port, String clientId, String auth) throws Exception {
+        HttpURLConnection conn = (HttpURLConnection) URI.create(
+            "http://127.0.0.1:" + port + "/events/poll?clientId=" + clientId).toURL().openConnection();
+        conn.setRequestMethod("GET");
+        if (auth != null) {
+            conn.setRequestProperty("Authorization", auth);
+        }
+   
```

**File**: `eventmesh-runtime/src/test/java/org/apache/eventmesh/runtime/security/SecurityProfileTest.java` (added, +135/-0)
```diff
@@ -0,0 +1,135 @@
+/*
+ * Licensed to the Apache Software Foundation (ASF) under one or more
+ * contributor license agreements.  See the NOTICE file distributed with
+ * this work for additional information regarding copyright ownership.
+ * The ASF licenses this file to You under the Apache License, Version 2.0
+ * (the "License"); you may not use this file except in compliance with
+ * the License.  You may obtain a copy of the License at
+ *
+ *     http://www.apache.org/licenses/LICENSE-2.0
+ *
+ * Unless required by applicable law or agreed to in writing, software
+ * distributed under the License is distributed on an "AS IS" BASIS,
+ * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+ * See the License for the specific language governing permissions and
+ * limitations under the License.
+ */
+
+package org.apache.eventmesh.runtime.security;
+
+import static org.junit.jupiter.api.Assertions.assertEquals;
+import static org.junit.jupiter.api.Assertions.assertFalse;
+import static org.junit.jupiter.api.Assertions.assertNotNull;
+import static org.junit.jupiter.api.Assertions.assertNull;
+import static org.junit.jupiter.api.Assertions.assertThrows;
+import static org.junit.jupiter.api.Assertions.assertTrue;
+
+import org.apache.eventmesh.common.wire.EventMeshFrame;
+import org.apache.eventmesh.runtime.security.gate.GateDecision;
+import org.apache.eventmesh.runtime.security.gate.RequestContext;
+
+import java.util.Collections;
+import java.util.Properties;
+
+import org.junit.jupiter.api.Test;
+
+/** Configuration → {@link SecurityProfile} (issue #5452). */
+class SecurityProfileTest {
+
+    private static Properties props(String... kv) {
+        Properties p = new Properties();
+        for (int i = 0; i < kv.length; i += 2) {
+            p.setProperty(kv[i], kv[i + 1]);
+        }
+        return p;
+    }
+
+    private static GateDecision decide(SecurityProfile profile, String credential, String clientId) {
+        RequestContext rc = RequestContext.builder(RequestContext.Operation.PUBLISH)
+            .topic("orders")
+            .clientId(clientId)
+            .credential(credential)
+            .remoteAddress("127.0.0.1")
+            .source("http")
+            .traceContext(Collections.emptyMap())
+            .build();
+        return profile.gate().check(rc, EventMeshFrame.event(Collections.emptyMap(), new byte[0]));
+    }
+
+    @Test
+    void noTokensMeansNoGateAndAWarning() {
+        SecurityProfile profile = SecurityProfile.from(props());
+        assertEquals(SecurityProfile.Mode.WARN, profile.mode());
+        assertFalse(profile.isConfigured());
+        assertNull(profile.gate());
+    }
+
+    @Test
+    void requiredModeRefusesToStartWithoutTokens() {
+        IllegalStateException e = assertThrows(IllegalStateException.class,
+            () -> SecurityProfile.from(props("eventmesh.security.mode", "required")));
+        assertTrue(e.getMessage().contains("eventmesh.security.tokens"), e.getMessage());
+    }
+
+    @Test
+    void disabledModeInstallsNothing() {
+        SecurityProfile profile = SecurityProfile.from(props(
+            "eventmesh.security.mode", "disabled",
+            "eventmesh.security.tokens", "t1"));
+        assertFalse(profile.isConfigured());
+    }
+
+    @Test
+    void unknownModeIsRejected() {
+        assertThrows(IllegalArgumentException.class,
+            () -> SecurityProfile.from(props("eventmesh.security.mode", "yolo")));
+    }
+
+    @Test
+    void tokensGateEveryRequest() {
+        SecurityProfile profile = SecurityProfile.from(props(
+            "eventmesh.security.mode", "required",
+            "eventmesh.security.tokens", "s3cret"));
+
+        assertTrue(profile.isConfigured());
+        assertFalse(decide(profile, null, "c1").isAllowed(), "missing credential");
+        assertFalse(decide(profile, "wrong", "c1").isAllowed(), "wrong credential");
+        assertTrue(decide(profile, "s3cret", "c1").isAllowed(), "raw token");
+        assertTrue(decide(profile, "Bearer s3cret", "c1").isAllowed(), "bearer spelling");
+    }
+
+    @Test
+    void aclRulesAreParsedAndDefaultDeny() {
+        SecurityProfile profile = SecurityProfile.from(props(
+            "eventmesh.security.mode", "required",
+            "eventmesh.security.tokens", "t1",
+            "eventmesh.security.acl.rules", "ALLOW:clientA:orders:PUBLISH;DENY:*:internal.*:ANY:100"));
+
+        assertNotNull(profile.gate());
+        assertTrue(decide(profile, "t1", "clientA").isAllowed(), "explicit allow");
+        assertFalse(decide(profile, "t1", "clientB").isAllowed(), "no matching rule → default deny");
+    }
+
+    @Test
+    void malformedAclRuleIsRejected() {
+        assertThrows(IllegalArgumentException.class, () -> SecurityProfile.from(props(
+            "eventmesh.security.tokens", "t1",
+            "eventmesh.security.acl.rules", "ALLOW:only-two")));
+    }
+
+    @Test
+    void quotaAndAuditAreWiredWhenEnabled() {
+     
```

---

### Incident Patch 3: `857f70a9` (2026-12-06)
**Commit Message**: [ISSUE #5453] Enforce the security gate on every data-plane HTTP endpoint (#5474)

**File**: `docs/architecture/security.md` (modified, +20/-0)
```diff
@@ -96,6 +96,26 @@ guard (`-Deventmesh.admin.token=<secret>`):
   accidentally. Only `/admin/health` (liveness probe) is exempt.
 - The comparison is constant-time (`MessageDigest.isEqual`).
 
+## Data plane: one gate for every endpoint (issue #5453)
+
+Every context registered on `UniHttpServer` goes through `register(path, handler, resolver)`,
+which resolves the request identity (topic / clientId / payload frame) and runs the
+`SecurityGate` (or the legacy `FilterChain`) **before** the handler. A handler can no longer
+opt out of authorization by simply not calling `checkSecurity(..)`.
+
+- `POST /events/publish-batch` is gated **per element**, with the same ACL / signature / quota
+  checks as a single publish; one denied element rejects the whole batch before anything is
+  published.
+- `POST /events/ack` requires the acknowledging `clientId` and refuses (403) a `deliveryId`
+  that belongs to another client — completing a foreign delivery used to advance that
+  subscriber's offset and lose the message for its owner.
+- `POST /internal/forward` is **not** a data-plane endpoint: it requires
+  `-Deventmesh.admin.token=<secret>` (constant-time compare) and answers **503** when none is
+  configured. With `-Deventmesh.internal.port=<port>` it is served on its own listener (bound
+  to loopback unless `-Deventmesh.internal.bind` says otherwise) instead of the public traffic
+  port, and `HttpForwarder` targets that port. An unknown `clientId` is answered with 404 —
+  `deliverLocal` no longer creates a buffer for a client it does not know.
+
 ## Where the code lives
 
 | Piece | Location |
```

**File**: `eventmesh-runtime/src/main/java/org/apache/eventmesh/runtime/boot/EventMeshApplication.java` (modified, +25/-1)
```diff
@@ -280,12 +280,19 @@ public void enableCluster(org.apache.eventmesh.runtime.cluster.MetaStore metaSto
         // dispatched through its LOCAL SubscriptionManager only and remote subscribers starved.
         org.apache.eventmesh.runtime.cluster.ClusterSubscriptionStore clusterSubs =
             new org.apache.eventmesh.runtime.cluster.ClusterSubscriptionStore(metaStore);
+        String internalToken = System.getProperty("eventmesh.admin.token");
+        if (internalToken == null || internalToken.isEmpty()) {
+            // #5453: /internal/forward is fail-closed without a token, so cross-instance
+            // forwarding cannot work until the operator configures one. Say so at boot.
+            log.error("cluster forwarding disabled: POST /internal/forward requires "
+                + "-Deventmesh.admin.token=<secret>; remote subscribers will not receive events");
+        }
         org.apache.eventmesh.runtime.cluster.ClusterCoordinator coordinator =
             new org.apache.eventmesh.runtime.cluster.ClusterCoordinator(
                 selfInstanceId, clusterSubs,
                 runtime.ingress()::deliverLocal,
                 new org.apache.eventmesh.runtime.cluster.HttpForwarder(
-                    clusterMembership, System.getProperty("eventmesh.admin.token")));
+                    clusterMembership, internalToken, internalPort()));
         runtime.ingress().withCluster(coordinator);
 
         // 5. #5359: flip the runtime's pull topology to PARTITION_OWNED_PULL and inject the shared
@@ -300,6 +307,19 @@ public void enableCluster(org.apache.eventmesh.runtime.cluster.MetaStore metaSto
             selfInstanceId, selfToken);
     }
 
+    /**
+     * #5453: the port peers serve {@code POST /internal/forward} on ({@code -Deventmesh.internal.port}).
+     * -1 (default) keeps it on the traffic port, protected by the mandatory internal token.
+     */
+    private static int internalPort() {
+        try {
+            return Integer.parseInt(System.getProperty("eventmesh.internal.port", "-1"));
+        } catch (NumberFormatException e) {
+            log.warn("invalid eventmesh.internal.port, falling back to the traffic port: {}", e.toString());
+            return -1;
+        }
+    }
+
     /** Start runtime + traffic HTTP + admin HTTP. Rolls back partial startup on failure (#5359). */
     public void start() throws Exception {
         try {
@@ -353,6 +373,10 @@ private void startupInternal() throws Exception {
             clusterMembership.setSelfAddress(forwardAddr);
             httpServer.withClusterMembership(clusterMembership);
         }
+        // #5453: /internal/forward never shares the public traffic port when a dedicated
+        // internal listener is configured, and always requires the internal token.
+        httpServer.withInternalPort(internalPort());
+        httpServer.withInternalToken(System.getProperty("eventmesh.admin.token"));
         if (agentRegistrar != null) {
             httpServer.withAgentRegistrar(agentRegistrar);
         }
```

**File**: `eventmesh-runtime/src/main/java/org/apache/eventmesh/runtime/cluster/HttpForwarder.java` (modified, +25/-1)
```diff
@@ -46,6 +46,8 @@ public class HttpForwarder implements Forwarder {
     private final ClusterMembership membership;
     private final HttpClient client;
     private final String bearerToken;
+    /** #5453: port of the peer's dedicated internal listener; <= 0 = traffic port. */
+    private final int internalPort;
 
     public HttpForwarder(ClusterMembership membership) {
         this(membership, null);
@@ -56,21 +58,43 @@ public HttpForwarder(ClusterMembership membership) {
      *                    ({@code eventmesh.admin.token}); null/empty sends none
      */
     public HttpForwarder(ClusterMembership membership, String bearerToken) {
+        this(membership, bearerToken, -1);
+    }
+
+    /**
+     * @param bearerToken  the internal token; the receiving side is fail-closed since #5453, so a
+     *                     clustered deployment MUST configure one
+     * @param internalPort the port peers serve {@code /internal/forward} on when they run a
+     *                     dedicated internal listener ({@code -Deventmesh.internal.port}); &lt;= 0
+     *                     keeps the traffic port
+     */
+    public HttpForwarder(ClusterMembership membership, String bearerToken, int internalPort) {
         this.membership = membership;
         this.bearerToken = bearerToken;
+        this.internalPort = internalPort;
         this.client = HttpClient.newBuilder()
             .connectTimeout(Duration.ofSeconds(3))
             .build();
     }
 
+    /** #5453: the internal endpoint URL, honouring a dedicated internal listener port. */
+    private String forwardUrl(String address) {
+        if (internalPort <= 0) {
+            return "http://" + address + "/internal/forward";
+        }
+        int colon = address.lastIndexOf(':');
+        String host = colon > 0 ? address.substring(0, colon) : address;
+        return "http://" + host + ":" + internalPort + "/internal/forward";
+    }
+
     @Override
     public boolean forward(String targetInstance, String clientId, String topic, EventMeshFrame event) {
         String address = membership.addressOf(targetInstance);
         if (address == null || address.isEmpty()) {
             log.warn("forward failed: no live address for instance {} (membership churn?)", targetInstance);
             return false;
         }
-        String url = "http://" + address + "/internal/forward";
+        String url = forwardUrl(address);
         String body = "{\"clientId\":\"" + clientId + "\",\"topic\":\"" + topic
             + "\",\"frameB64\":\"" + Base64.getEncoder().encodeToString(event.encode()) + "\"}";
         try {
```

**File**: `eventmesh-runtime/src/main/java/org/apache/eventmesh/runtime/delivery/ReliableDispatcher.java` (modified, +11/-0)
```diff
@@ -405,6 +405,17 @@ public java.util.Set<String> pendingIdsForTest() {
         return new java.util.HashSet<>(liveDeliveries.keySet());
     }
 
+    /**
+     * #5453: the client an in-flight delivery belongs to, or {@code null} when the delivery is
+     * unknown / already retired. The HTTP ACK edge uses it to refuse a third party completing
+     * somebody else's delivery (which silently advanced that subscriber's offset and lost the
+     * message for the real owner).
+     */
+    public String clientOf(String deliveryId) {
+        Delivery d = currentRecord(deliveryId);
+        return d == null ? null : d.getClientId();
+    }
+
     /** Test accessors for the injected stores (#5378). */
     public DeliveryStateStore stateStoreForTest() {
         return stateStore;
```

**File**: `eventmesh-runtime/src/main/java/org/apache/eventmesh/runtime/http/UniHttpServer.java` (modified, +387/-192)
```diff
@@ -43,6 +43,7 @@
 import com.fasterxml.jackson.databind.ObjectMapper;
 import com.fasterxml.jackson.databind.node.ObjectNode;
 import com.sun.net.httpserver.HttpExchange;
+import com.sun.net.httpserver.HttpHandler;
 import com.sun.net.httpserver.HttpServer;
 
 import lombok.extern.slf4j.Slf4j;
@@ -68,11 +69,18 @@ public class UniHttpServer {
     /** §13.8.2 max message size — payloads larger than this are rejected with 413. */
     static final long MAX_MESSAGE_SIZE = 1024 * 1024;
 
+    /** #5453: the internal forwarding endpoint's own credential; unset = fail closed (503). */
+    private static final String INTERNAL_TOKEN_PROPERTY = "eventmesh.admin.token";
+
     private final UniIngressService ingress;
     private final UniAdminService admin;
     private final ObjectMapper mapper = new ObjectMapper();
 
     private HttpServer server;
+    /** #5453: optional dedicated listener for {@code /internal/forward} (never the traffic port). */
+    private HttpServer internalServer;
+    private int internalPort = -1;
+    private volatile String internalToken = System.getProperty(INTERNAL_TOKEN_PROPERTY);
     private javax.net.ssl.SSLContext sslContext;
     private org.apache.eventmesh.runtime.security.FilterChain filterChain;
     private org.apache.eventmesh.runtime.security.gate.SecurityGate securityGate;
@@ -181,6 +189,23 @@ public UniHttpServer withSessionRouter(org.apache.eventmesh.runtime.session.Sess
         return this;
     }
 
+    /**
+     * #5453: serve {@code POST /internal/forward} on its own listener instead of the public
+     * traffic port. {@code port < 0} (the default) keeps it on the traffic port, where it is
+     * protected by the mandatory internal token instead. The listener binds to loopback unless
+     * {@code -Deventmesh.internal.bind} names another address.
+     */
+    public UniHttpServer withInternalPort(int port) {
+        this.internalPort = port;
+        return this;
+    }
+
+    /** #5453: override the internal forwarding token (tests; production reads {@code eventmesh.admin.token}). */
+    public UniHttpServer withInternalToken(String token) {
+        this.internalToken = token;
+        return this;
+    }
+
     /**
      * Bind to {@code port} (0 = auto-select) and start serving.
      *
@@ -205,38 +230,50 @@ public void configure(com.sun.net.httpserver.HttpsParameters params) {
         } else {
             server = HttpServer.create(new InetSocketAddress(port), 0);
         }
-        server.createContext("/events/publish", this::publish);
-        server.createContext("/events/publish-batch", this::publishBatch);
-        server.createContext("/events/subscribe", this::subscribe);
-        server.createContext("/events/unsubscribe", this::unsubscribe);
-        server.createContext("/events/ack", this::ack);
-        // #5376: the receiving side of cross-instance forwarding (HttpForwarder POSTs here).
-        server.createContext("/internal/forward", this::internalForward);
-        server.createContext("/events/poll", this::poll);
-        server.createContext("/events/request", this::request);
-        server.createContext("/events/reply", this::reply);
-        server.createContext("/events/stream", this::stream);
-        server.createContext("/events/lite/create", this::liteCreate);
+        // #5453: every context is registered through register(..), which runs the security gate
+        // before the handler. A handler can no longer opt out of authorization by simply not
+        // calling checkSecurity(..).
+        register("/events/publish", this::publish, this::publishFrameTarget);
+        register("/events/publish-batch", this::publishBatch, this::publishBatchTarget);
+        register("/events/subscribe", this::subscribe, this::jsonBodyTarget);
+        register("/events/unsubscribe", this::unsubscribe, this::jsonBodyTarget);
+        register("/events/ack", this::ack, this::jsonBodyTarget);
+        register("/events/poll", this::poll, this::queryTarget);
+        register("/events/request", this::request, this::publishFrameTarget);
+        register("/events/reply", this::reply, this::jsonBodyTarget);
+        register("/events/stream", this::stream, this::queryTarget);
+        register("/events/lite/create", this::liteCreate, this::rawBodyTarget);
         // NOTE: publish-bytes/poll-bytes must precede publish/poll — HttpServer matches by longest
         // prefix and "/events/lite/publish" is a prefix of "/events/lite/publish-bytes".
-        server.createContext("/events/lite/publish-bytes", this::litePublishBytes);
-        server.createContext("/events/lite/poll-bytes", this::litePollBytes);
-        server.createContext("/events/lite/publish", this::litePublish);
-        server.createContext("/events/lite/poll", this::litePoll);
-        server.createContext("/agent/register", this::agentRegister);
-        server.createContext("/agent/ready", this::agentReady);
-        server.createContext("/agent/heartbeat", this::agent
```

**File**: `eventmesh-runtime/src/main/java/org/apache/eventmesh/runtime/ingress/UniIngressService.java` (modified, +31/-0)
```diff
@@ -509,13 +509,35 @@ private boolean isExpired(org.apache.eventmesh.common.wire.EventMeshFrame event)
      * Local delivery for one subscriber — handed to the reliability layer + the subscriber's push
      * channel. Exposed so a {@link org.apache.eventmesh.runtime.cluster.ClusterCoordinator} can route
      * same-instance targets here while forwarding remote ones.
+     *
+     * <p>#5453: returns {@code false} for a {@code clientId} this instance does not know. It used to
+     * create a channel on demand and unconditionally answer {@code true}, so the
+     * {@code 404 no such client} branch of {@code POST /internal/forward} was unreachable and any
+     * caller could inject a frame into a buffer it had just created for a foreign client id.</p>
      */
     public boolean deliverLocal(String topic, String clientId, org.apache.eventmesh.common.wire.EventMeshFrame event) {
+        if (!hasLocalClient(clientId)) {
+            log.warn("deliverLocal rejected: no local client {} on topic {}", clientId, topic);
+            return false;
+        }
         long offset = nextOffset(topic);
         dispatcher.deliver(topic, -1, offset, event, clientId, channelFor(clientId));
         return true;
     }
 
+    /**
+     * #5453: does this instance hold any state for {@code clientId} — a subscription, a registered
+     * push channel, or a push buffer? Used to fail closed on delivery injection for unknown clients.
+     */
+    public boolean hasLocalClient(String clientId) {
+        if (clientId == null || clientId.isEmpty()) {
+            return false;
+        }
+        return channels.containsKey(clientId)
+            || pushService.clientIds().contains(clientId)
+            || !subscriptionManager.topicsForClient(clientId).isEmpty();
+    }
+
     /**
      * Enable multi-instance coordination: when set, {@link #pullAndDispatch} routes each event
      * through the cluster coordinator (local targets via {@link #deliverLocal}, remote via forward).
@@ -774,6 +796,15 @@ public boolean ack(String deliveryId) {
         return pushService.ack(deliveryId);
     }
 
+    /**
+     * #5453: the client an in-flight delivery belongs to, or {@code null} when the delivery is
+     * unknown here. The HTTP ACK edge compares it with the caller's client id so a third party
+     * cannot complete (and thereby silently drop) another client's delivery.
+     */
+    public String deliveryOwner(String deliveryId) {
+        return dispatcher.clientOf(deliveryId);
+    }
+
     /**
      * Drive retry / DLQ. Call periodically from a scheduler.
      */
```

**File**: `eventmesh-runtime/src/test/java/org/apache/eventmesh/runtime/http/UniHttpServerAckErrorTest.java` (modified, +2/-2)
```diff
@@ -120,7 +120,7 @@ void ackOfFencedDeliveryReturnsAnHttpResponse() throws Exception {
         conn.setDoOutput(true);
         conn.setRequestProperty("Content-Type", "application/json");
         try (OutputStream out = conn.getOutputStream()) {
-            out.write(("{\"deliveryId\":\"" + deliveryId + "\"}").getBytes(StandardCharsets.UTF_8));
+            out.write(("{\"deliveryId\":\"" + deliveryId + "\",\"clientId\":\"c1\"}").getBytes(StandardCharsets.UTF_8));
         }
 
         // Reading the response code must not blow up with a closed connection.
@@ -143,7 +143,7 @@ void ackOfUnknownDeliveryReturns404() throws Exception {
         conn.setDoOutput(true);
         conn.setRequestProperty("Content-Type", "application/json");
         try (OutputStream out = conn.getOutputStream()) {
-            out.write("{\"deliveryId\":\"d-does-not-exist\"}".getBytes(StandardCharsets.UTF_8));
+            out.write("{\"deliveryId\":\"d-does-not-exist\",\"clientId\":\"c1\"}".getBytes(StandardCharsets.UTF_8));
         }
         assertEquals(404, conn.getResponseCode());
     }
```

**File**: `eventmesh-runtime/src/test/java/org/apache/eventmesh/runtime/http/UniHttpServerGateCoverageTest.java` (added, +305/-0)
```diff
@@ -0,0 +1,305 @@
+/*
+ * Licensed to the Apache Software Foundation (ASF) under one or more
+ * contributor license agreements.  See the NOTICE file distributed with
+ * this work for additional information regarding copyright ownership.
+ * The ASF licenses this file to You under the Apache License, Version 2.0
+ * (the "License"); you may not use this file except in compliance with
+ * the License.  You may obtain a copy of the License at
+ *
+ *     http://www.apache.org/licenses/LICENSE-2.0
+ *
+ * Unless required by applicable law or agreed to in writing, software
+ * distributed under the License is distributed on an "AS IS" BASIS,
+ * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+ * See the License for the specific language governing permissions and
+ * limitations under the License.
+ */
+
+package org.apache.eventmesh.runtime.http;
+
+import static org.junit.jupiter.api.Assertions.assertEquals;
+import static org.junit.jupiter.api.Assertions.assertTrue;
+
+import org.apache.eventmesh.api.SendCallback;
+import org.apache.eventmesh.api.SendResult;
+import org.apache.eventmesh.api.storage.MeshStoragePlugin;
+import org.apache.eventmesh.common.wire.EventMeshFrame;
+import org.apache.eventmesh.runtime.admin.UniAdminService;
+import org.apache.eventmesh.runtime.ingress.UniIngressService;
+import org.apache.eventmesh.runtime.offset.InMemoryOffsetStore;
+import org.apache.eventmesh.runtime.security.FilterChain;
+import org.apache.eventmesh.runtime.security.FilterContext;
+import org.apache.eventmesh.runtime.security.FilterVerdict;
+import org.apache.eventmesh.runtime.security.IngressFilter;
+import org.apache.eventmesh.runtime.security.TokenAuthFilter;
+import org.apache.eventmesh.runtime.security.gate.SecurityGate;
+import org.apache.eventmesh.runtime.transport.http.LegacyHttpBridge;
+
+import java.io.IOException;
+import java.io.InputStream;
+import java.io.OutputStream;
+import java.net.HttpURLConnection;
+import java.net.URI;
+import java.nio.charset.StandardCharsets;
+import java.util.ArrayList;
+import java.util.Collections;
+import java.util.List;
+import java.util.Properties;
+import java.util.Queue;
+import java.util.concurrent.ConcurrentHashMap;
+import java.util.concurrent.ConcurrentLinkedQueue;
+
+import org.junit.jupiter.api.AfterEach;
+import org.junit.jupiter.api.Test;
+
+/**
+ * Issue #5453: every data-plane endpoint registered on {@link UniHttpServer} must pass the
+ * security gate, and the endpoints that act on somebody else's state must refuse a foreign caller.
+ *
+ * <p>Before the fix only eight handlers called {@code checkSecurity(..)}; {@code publish-batch},
+ * {@code unsubscribe}, {@code ack}, {@code reply}, {@code stream}, the legacy bridge and
+ * {@code /internal/forward} served unauthenticated traffic, {@code ack} completed any delivery id
+ * without an ownership check, and {@code /internal/forward} was fully open when no admin token was
+ * configured.</p>
+ */
+class UniHttpServerGateCoverageTest {
+
+    private static final String TOKEN = "good-token";
+
+    private UniHttpServer server;
+    private UniIngressService ingress;
+    private InMemStorage storage;
+
+    @AfterEach
+    void tearDown() {
+        if (server != null) {
+            server.stop();
+            server = null;
+        }
+    }
+
+    private void boot(IngressFilter... filters) throws Exception {
+        storage = new InMemStorage();
+        ingress = new UniIngressService(storage, new InMemoryOffsetStore());
+        server = new UniHttpServer(ingress, new UniAdminService(ingress))
+            .withSecurityGate(new SecurityGate(new FilterChain(filters), null, null))
+            .withInternalToken("internal-secret")
+            .withLegacyEndpoints(new LegacyHttpBridge(ingress, null, null, null, null));
+        boundPort = server.start(0);
+    }
+
+    private int boundPort;
+
+    // ---- 1. no endpoint serves unauthenticated traffic ----
+
+    @Test
+    void everyRegisteredEndpointRejectsAnUnauthenticatedRequest() throws Exception {
+        boot(new TokenAuthFilter(Collections.singleton(TOKEN)));
+
+        String[][] endpoints = {
+            {"POST", "/events/publish?topic=t"},
+            {"POST", "/events/publish-batch?topic=t"},
+            {"POST", "/events/subscribe"},
+            {"POST", "/events/unsubscribe"},
+            {"POST", "/events/ack"},
+            {"GET", "/events/poll?clientId=victim"},
+            {"POST", "/events/request?topic=t"},
+            {"POST", "/events/reply"},
+            {"GET", "/events/stream?clientId=victim"},
+            {"POST", "/events/lite/create?topic=t&lite=l"},
+            {"POST", "/events/lite/publish?topic=t&lite=l"},
+            {"GET", "/events/lite/poll?topic=t&lite=l"},
+            {"POST", "/events/lite/publish-bytes?topic=t&lite=l"},
+            {"GET", "/events/lite/poll-bytes?topic=t&lite=l"},
+            {"POST", "/agent/register"},
+            {"POST", "/agent/ready"},
+         
```

#### Recent Merged Pull Requests:
- **PR #5478** (2026-12-07): [CHORE] Refresh repository labels in .asf.yaml (@qqeasonchen)
- **PR #5477** (2026-12-06): [ISSUE #5458] Bound HTTP request bodies instead of trusting the Content-Length header (@qqeasonchen)
- **PR #5476** (2026-12-06): [ISSUE #5455] Derive the ACL principal and quota key from the credential (@qqeasonchen)
- **PR #5475** (2026-12-06): [ISSUE #5454] Authenticate the agent and session control-plane endpoints (@qqeasonchen)
- **PR #5474** (2026-12-06): [ISSUE #5453] Enforce the security gate on every data-plane HTTP endpoint (@qqeasonchen)
- **PR #5473** (2026-12-06): [ISSUE #5452] Install a SecurityGate from configuration in main() (@qqeasonchen)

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

## X. [] Fix TenantQuotaManager accounting and QuotaHandle idempotency

**RULE**:
When implementing operations in `eventmesh-runtime/src/main/java/org/apache/eventmesh/runtime/security/gate/QuotaHandle.java`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in apache/eventmesh. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `8676b96f`: [] Fix TenantQuotaManager accounting and QuotaHandle idempotency. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Java data structures, boundary deserialization, API parsing, or resource lifecycles matching `eventmesh-runtime/src/main/java/org/apache/eventmesh/runtime/security/gate/QuotaHandle.java`.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Verified production-grade fix pattern:
import java.util.concurrent.atomic.AtomicBoolean;

    /** #5459: idempotent under concurrency — a plain boolean let two threads release twice. */
    private final AtomicBoolean closed = new AtomicBoolean();
        if (!closed.compareAndSet(false, true)) {
            return;
        }
        if (!releasable) {
```

**NEGATIVE CONSTRAINT**:
```java
// Induced defect failure mode:
    private boolean closed;
        if (closed || !releasable) {
            closed = true;
        closed = true;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `8676b96f` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
