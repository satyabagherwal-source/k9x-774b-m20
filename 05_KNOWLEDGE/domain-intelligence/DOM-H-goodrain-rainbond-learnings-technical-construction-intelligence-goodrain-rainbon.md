# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: goodrain-rainbond-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "goodrain-rainbond-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T01:08:07.992Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-goodrain-rainbond-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [goodrain-rainbond-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T01:08:07.992Z`  
> **Learning ID**: `LEARN-EVO-goodrain-rainbond-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), B (Product Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), C (Market & Business Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from goodrain-rainbond-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/goodrain-rainbond-learnings.md`  
> **Source**: github ([https://github.com/goodrain/rainbond](https://github.com/goodrain/rainbond))  
> **Source Version**: `0c37a4fb`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-09T01:07:56.014Z  
> **Learning ID**: `learn-github-goodrain-rainbond`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): goodrain/rainbond

> **Canonical Artifact**: `07_PROJECT_LEARNING/goodrain-rainbond-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/goodrain/rainbond](https://github.com/goodrain/rainbond))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-09T01:07:56.008Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `goodrain/rainbond`
- **Description**: Rainbond is an open-source container platform that requires no Kubernetes expertise. Its core capabilities are 100% open source.  It abstracts away infrastructure complexity and provides a unified way to deploy and manage business applications, AI-generated projects, open-source AI software, and large language model services. AI helps teams deploy 
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 6320 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `api/eventlog/util/buffer.go`
```
// Copyright (C) 2014-2018 Goodrain Co., Ltd.
// RAINBOND, Application Management Platform

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
// the Free Software Foundation, either version 3 of the License, or
// (at your option) any later version. For any non-GPL usage of Rainbond,
// one or multiple Commercial Licenses authorized by Goodrain Co., Ltd.
// must be obtained first.

// This program is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
// GNU General Public License for more details.

// You should have received a copy of the GNU General Public License
// along with this program. If not, see <http://www.gnu.org/licenses/>.

package util

import (
	"bytes"
	"io"
	"sync"
)

type Buffer struct {
	b *bytes.Buffer
	m sync.Mutex
}

func NewBuffer(source []byte) *Buffer {
	return &Buffer{
		b: bytes.NewBuffer(source),
		m: sync.Mutex{},
	}
}
func (b *Buffer) Read(p []byte) (n int, err error) {
	b.m.Lock()
	defer b.m.Unlock()
	return b.b.Read(p)
}
func (b *Buffer) Write(p []byte) (n int, err error) {
	b.m.Lock()
	defer b.m.Unlock()
	return b.b.Write(p)
}
func (b *Buffer) String() string {
	b.m.Lock()
	defer b.m.Unlock()
	return b.b.String()
}
func (b *Buffer) Bytes() []byte {
	b.m.Lock()
	defer b.m.Unlock()
	return b.b.Bytes()
}
func (b *Buffer) Cap() int {
	b.m.Lock()
	defer b.m.Unlock()
	return b.b.Cap()
}
func (b *Buffer) Grow(n int) {
	b.m.Lock()
	defer b.m.Unlock()
	b.b.Grow(n)
}
func (b *Buffer) Len() int {
	b.m.Lock()
	defer b.m.Unlock()
	return b.b.Len()
}
func (b *Buffer) Next(n int) []byte {
	b.m.Lock()
	defer b.m.Unlock()
	return b.b.Next(n)
}
func (b *Buffer) ReadByte() (c byte, err error) {
	b.m.Lock()
	defer b.m.Unlock()
	return b.b.ReadByte()
}
func (b *Buffer) ReadBytes(delim byte) (line []byte, err error) {
	b.m.Lock()
	defer b.m.Unlock()
	return b.b.ReadBytes(delim)
}
func (b *Buffer) ReadFrom(r io.Reader) (n int64, err error) {
	b.m.Lock()
	defer b.m.Unlock()
	return b.b.ReadFrom(r)
}
func (b *Buffer) ReadRune() (r rune, size int, err error) {
	b.m.Lock()
	defer b.m.Unlock()
	return b.b.ReadRune()
}
func (b *Buffer) ReadString(delim byte) (line string, err error) {
	b.m.Lock()
	defer b.m.Unlock()
	return b.b.ReadString(delim)
}
func (b *Buffer) Reset() {
	b.m.Lock()
	defer b.m.Unlock()
	b.b.Reset()
}
func (b *Buffer) Truncate(n int) {
	b.m.Lock()
	defer b.m.Unlock()
	b.b.Truncate(n)
}
func (b *Buffer) UnreadByte() error {
	b.m.Lock()
	defer b.m.Unlock()
	return b.b.UnreadByte()
}
func (b *Buffer) UnreadRune() error {
	b.m.Lock()
	defer b.m.Unlock()
	return b.b.UnreadRune()
}
func (b *Buffer) WriteByte(c byte) error {
	b.m.Lock()
	defer b.m.Unlock()
	return b.b.WriteByte(c)
}
func (b *Buffer) WriteRune(r rune) (n int, err error) {
	b.m.Lock()
	defer b.m.Unlock()
	return b.b.WriteRune(r)
}
func (b *Buffer) WriteString(s string) (n int, err error) {
	b.m.Lock()
	defer b.m.Unlock()
	return b.b.WriteString(s)
}
func (b *Buffer) WriteTo(w io.Writer) (n int64, err error) {
	b.m.Lock()
	defer b.m.Unlock()
	return b.b.WriteTo(w)
}

```

### Core Architecture Module: `api/eventlog/util/common.go`
```
// Copyright (C) 2014-2018 Goodrain Co., Ltd.
// RAINBOND, Application Management Platform

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
// the Free Software Foundation, either version 3 of the License, or
// (at your option) any later version. For any non-GPL usage of Rainbond,
// one or multiple Commercial Licenses authorized by Goodrain Co., Ltd.
// must be obtained first.

// This program is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
// GNU General Public License for more details.

// You should have received a copy of the GNU General Public License
// along with this program. If not, see <http://www.gnu.org/licenses/>.

package util

import (
	"errors"
	"fmt"
	"net"
	"runtime"
	"strings"

	"os"

	"io/ioutil"

	"regexp"

	"github.com/sirupsen/logrus"
	"github.com/tidwall/gjson"
)

func Source(l *logrus.Entry) *logrus.Entry {
	_, file, line, ok := runtime.Caller(2)
	if !ok {
		file = "<???>"
		line = 1
	} else {
		slash := strings.LastIndex(file, "/")
		file = file[slash+1:]
	}
	return l.WithField("source", fmt.Sprintf("%s:%d", file, line))
}

//ExternalIP 获取本机ip
func ExternalIP() (net.IP, error) {
	ifaces, err := net.Interfaces()
	if err != nil {
		return nil, err
	}
	for _, iface := range ifaces {
		if iface.Flags&net.FlagUp == 0 {
			continue // interface down
		}
		if iface.Flags&net.FlagLoopback != 0 {
			continue // loopback interface
		}
		addrs, err := iface.Addrs()
		if err != nil {
			return nil, err
		}
		for _, addr := range addrs {
			var ip net.IP
			switch v := addr.(type) {
			case *net.IPNet:
				ip = v.IP
			case *net.IPAddr:
				ip = v.IP
			}
			if ip == nil || ip.IsLoopback() {
				continue
			}
			ip = ip.To4()
			if ip == nil {
				continue // not an ipv4 address
			}
			return ip, nil
		}
	}
	return nil, errors.New("are you connected to the network?")
}

//GetHostID 获取机器ID
func GetHostID(nodeIDFile string) (string, error) {
	_, err := os.Stat(nodeIDFile)
	if err != nil {
		return "", err
	}
	body, err := ioutil.ReadFile(nodeIDFile)
	if err != nil {
		return "", err
	}
	info := strings.Split(strings.TrimSpace(string(body)), "=")
	if len(info) == 2 {
		return info[1], nil
	}
	return "", fmt.Errorf("Invalid host uuid from file")
}

var rex *regexp.Regexp

//Format 格式化处理监控数据
func Format(source map[string]gjson.Result) map[string]interface{} {
	defer func() {
		if r := recover(); r != nil {
			logrus.Warnf("error deal with source msg %v", source)
		}
	}()
	if rex == nil {
		var err error
		rex, err = regexp.Compile(`\d+\.\d{3,}`)
		if err != nil {
			logrus.Error("create regexp error.", err.Error())
			return nil
		}
	}

	var data = make(map[string]interface{})

	for k, v := range source {
		if rex.MatchString(v.String()) {
			d := strings.Split(v.String(), ".")
			data[k] = fmt.Sprintf("%s.%s", d[0], d[1][0:2])
		} else {
			data[k] = v.String()
		}
	}
	return data
}

```

### Core Architecture Module: `api/eventlog/util/conn.go`
```
// Copyright (C) 2014-2018 Goodrain Co., Ltd.
// RAINBOND, Application Management Platform

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
// the Free Software Foundation, either version 3 of the License, or
// (at your option) any later version. For any non-GPL usage of Rainbond,
// one or multiple Commercial Licenses authorized by Goodrain Co., Ltd.
// must be obtained first.

// This program is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
// GNU General Public License for more details.

// You should have received a copy of the GNU General Public License
// along with this program. If not, see <http://www.gnu.org/licenses/>.

package util

import (
	"errors"
	"io"
	"net"
	"strings"
	"sync"
	"sync/atomic"
	"time"

	"golang.org/x/net/context"

	"github.com/sirupsen/logrus"
)

// Error type
var (
	ErrConnClosing   = errors.New("use of closed network connection")
	ErrWriteBlocking = errors.New("write packet was blocking")
	ErrReadBlocking  = errors.New("read packet was blocking")
)

// Conn exposes a set of callbacks for the various events that occur on a connection
type Conn struct {
	srv               *Server
	conn              *net.TCPConn  // the raw connection
	extraData         interface{}   // to save extra data
	closeOnce         sync.Once     // close the conn, once, per instance
	closeFlag         int32         // close flag
	closeChan         chan struct{} // close chanel
	packetSendChan    chan Packet   // packet send chanel
	packetReceiveChan chan Packet   // packeet receive chanel
	buffer            *Buffer
	ctx               context.Context
	pro               Protocol
	timer             *time.Timer
}

// ConnCallback is an interface of methods that are used as callbacks on a connection
type ConnCallback interface {
	// OnConnect is called when the connection was accepted,
	// If the return value of false is closed
	OnConnect(*Conn) bool

	// OnMessage is called when the connection receives a packet,
	// If the return value of false is closed
	OnMessage(Packet) bool

	// OnClose is called when the connection closed
	OnClose(*Conn)
}

// newConn returns a wrapper of raw conn
func newConn(conn *net.TCPConn, srv *Server, ctx context.Context) *Conn {
	p := &MessageProtocol{}
	p.SetConn(conn)
	conn.SetLinger(3)
	conn.SetReadBuffer(1024 * 1024 * 24)
	return &Conn{
		ctx:               ctx,
		srv:               srv,
		conn:              conn,
		closeChan:         make(chan struct{}),
		packetSendChan:    make(chan Packet, srv.config.PacketSendChanLimit),
		packetReceiveChan: make(chan Packet, srv.config.PacketReceiveChanLimit),
		pro:               p,
	}
}

// GetExtraData gets the extra data from the Conn
func (c *Conn) GetExtraData() interface{} {
	return c.extraData
}

// PutExtraData puts the extra data with the Conn
func (c *Conn) PutExtraData(data interface{}) {
	c.extraData = data
}

// GetRawConn returns the raw net.TCPConn from the Conn
func (c *Conn) GetRawConn() *net.TCPConn {
	return c.conn
}

// Close closes the connection
func (c *Conn) Close() {
	c.closeOnce.Do(func() {
		atomic.StoreInt32(&c.closeFlag, 1)
		close(c.closeChan)
		close(c.packetSendChan)
		close(c.packetReceiveChan)
		c.conn.Close()
		c.srv.callback.OnClose(c)
	})
}

// IsClosed indicates whether or not the connection is closed
func (c *Conn) IsClosed() bool {
	return atomic.LoadInt32(&c.closeFlag) == 1
}

// AsyncWritePacket async writes a packet, this method will never block
func (c *Conn) AsyncWritePacket(p Packet, timeout time.Duration) (err error) {
	if c.IsClosed() {
		return ErrConnClosing
	}

	defer func() {
		if e := recover(); e != nil {
			err = ErrConnClosing
		}
	}()

	if timeout == 0 {
		select {
		case c.packetSendChan <- p:
			return nil

		default:
			return ErrWriteBlocking
		}

	} else {
		select {
		case c.packetSendChan <- p:
			return nil

		case <-c.closeChan:
			return ErrConnClosing

		case <-time.After(timeout):
			return ErrWriteBlocking
		}
	}
}

// Do it
func (c *Conn) Do() {
	if !c.srv.callback.OnConnect(c) {
		return
	}
	asyncDo(c.readLoop, c.srv.waitGroup)
}

var timeOut = time.Second * 15

func (c *Conn) readLoop() {
	defer func() {
		if err := recover(); err != nil {
			logrus.Error(err)
		}
		c.Close()
	}()
	//15秒未接受到消息或ping,则关闭连接
	c.timer = time.NewTimer(timeOut)
	defer c.timer.Stop()
	asyncDo(c.readPing, c.srv.waitGroup)
	for {
		select {
		case <-c.srv.exitChan:
			return
		case <-c.ctx.Done():
			return
		case <-c.closeChan:
			return
		default:
		}
		p, err := c.pro.ReadPacket()
		if err == io.EOF {
			return
		}
		if err == io.ErrUnexpectedEOF {
			return
		}
		if err == errClosed {
			return
		}
		if err == io.ErrNoProgress {
			return
		}
		if err != nil {
			if strings.HasSuffix(err.Error(), "use of closed network connection") {
				logrus.Error("use of closed network connection")
				return
			}
			logrus.Error("read package error:", err.Error())
			return
		}
		if p.IsNull() {
			return
		}
		if p.IsPing() {
			if ok := c.timer.Reset(timeOut); !ok {
				c.timer = time.NewTimer(timeOut)
			}
			continue
		}
		if ok := c.srv.callback.OnMessage(p); !ok {
			continue
		}
		if ok := c.timer.Reset(timeOut); !ok {
			c.timer = time.NewTimer(timeOut)
		}
	}
}

func (c *Conn) readPing() {
	for {
		select {
		case <-c.srv.exitChan:
			return
		case <-c.ctx.Done():
			return
		case <-c.closeChan:
			return
		case <-c.timer.C:
			logrus.Debug("can not receive message more than 15s.close the con")
			c.conn.Close()
			return

		}
	}
}

func asyncDo(fn func(), wg *sync.WaitGroup) {
	//wg.Add(1)
	go func() {
		fn()
		//wg.Done()
	}()
}

```

### Core Architecture Module: `api/eventlog/util/file.go`
```
// Copyright (C) 2014-2018 Goodrain Co., Ltd.
// RAINBOND, Application Management Platform

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
// the Free Software Foundation, either version 3 of the License, or
// (at your option) any later version. For any non-GPL usage of Rainbond,
// one or multiple Commercial Licenses authorized by Goodrain Co., Ltd.
// must be obtained first.

// This program is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
// GNU General Public License for more details.

// You should have received a copy of the GNU General Public License
// along with this program. If not, see <http://www.gnu.org/licenses/>.

package util

import "os"

//AppendToFile 文件名字(带全路径)
// content: 写入的内容
func AppendToFile(fileName string, content string) error {
	f, err := os.OpenFile(fileName, os.O_WRONLY|os.O_APPEND|os.O_CREATE, 0644)
	if err != nil {
		return err
	}
	_, err = f.WriteString(content)
	defer f.Close()
	return err
}

```

### Core Architecture Module: `api/eventlog/util/filepath.go`
```
package util

import (
	"crypto/sha256"
	"fmt"
	"path"
	"strconv"
)

// DockerLogFilePath returns the directory to save Docker log files
func DockerLogFilePath(homepath, key string) string {
	return path.Join(homepath, getServiceAliasID(key))
}

// DockerLogFileName returns the file name of Docker log file.
func DockerLogFileName(filePath string) string {
	return path.Join(filePath, "stdout.log")
}

//python:
//new_word = str(ord(string[10])) + string + str(ord(string[3])) + 'log' + str(ord(string[2]) / 7)
//new_id = hashlib.sha224(new_word).hexdigest()[0:16]
//
func getServiceAliasID(ServiceID string) string {
	if len(ServiceID) > 11 {
		newWord := strconv.Itoa(int(ServiceID[10])) + ServiceID + strconv.Itoa(int(ServiceID[3])) + "log" + strconv.Itoa(int(ServiceID[2])/7)
		ha := sha256.New224()
		ha.Write([]byte(newWord))
		return fmt.Sprintf("%x", ha.Sum(nil))[0:16]
	}
	return ServiceID
}

// EventLogFilePath returns the directory to save event log files
func EventLogFilePath(homePath string) string {
	return path.Join(homePath, "eventlog")
}

// EventLogFileName returns the file name of event log file.
func EventLogFileName(filePath, key string) string {
	return path.Join(filePath, key+".log")
}

```

### Core Architecture Module: `api/eventlog/util/protocol.go`
```
// Copyright (C) 2014-2018 Goodrain Co., Ltd.
// RAINBOND, Application Management Platform

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
// the Free Software Foundation, either version 3 of the License, or
// (at your option) any later version. For any non-GPL usage of Rainbond,
// one or multiple Commercial Licenses authorized by Goodrain Co., Ltd.
// must be obtained first.

// This program is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
// GNU General Public License for more details.

// You should have received a copy of the GNU General Public License
// along with this program. If not, see <http://www.gnu.org/licenses/>.

package util

import (
	"bufio"
	"bytes"
	"encoding/binary"
	"errors"
	"io"
	"net"
	"time"
)

type Packet interface {
	Serialize() []byte
	IsNull() bool
	IsPing() bool
}

type MessagePacket struct {
	data   string
	isPing bool
}

var errClosed = errors.New("conn is closed")

func (m *MessagePacket) Serialize() []byte {
	return []byte(m.data)
}

func (m *MessagePacket) IsNull() bool {
	return len(m.data) == 0 && !m.isPing
}

func (m *MessagePacket) IsPing() bool {
	return m.isPing
}

type Protocol interface {
	SetConn(conn *net.TCPConn)
	ReadPacket() (Packet, error)
}

type MessageProtocol struct {
	conn      *net.TCPConn
	reader    *bufio.Reader
	cache     *bytes.Buffer
	cacheSize int64
}

func (m *MessageProtocol) SetConn(conn *net.TCPConn) {
	m.conn = conn
	m.reader = bufio.NewReader(conn)
	m.cache = bytes.NewBuffer(nil)
}

//ReadPacket 获取消息流
func (m *MessageProtocol) ReadPacket() (Packet, error) {
	if m.reader != nil {
		message, err := m.Decode()
		if err != nil {
			return nil, err
		}
		if m.isPing(message) {
			return &MessagePacket{isPing: true}, nil
		}
		return &MessagePacket{data: message}, nil
	}
	return nil, errClosed
}
func (m *MessageProtocol) isPing(s string) bool {
	return s == "0x00ping"
}

const maxConsecutiveEmptyReads = 100

//Decode 解码数据流
func (m *MessageProtocol) Decode() (string, error) {
	// 读取消息的长度
	lengthByte, err := m.reader.Peek(4)
	if err != nil {
		return "", err
	}
	lengthBuff := bytes.NewBuffer(lengthByte)
	var length int32
	err = binary.Read(lengthBuff, binary.LittleEndian, &length)
	if err != nil {
		return "", err
	}
	if length == 0 {
		return "", errClosed
	}
	if int32(m.reader.Buffered()) < length+4 {
		var retry = 0
		for m.cacheSize < int64(length+4) {
			//read size must <= length+4
			readSize := int64(length+4) - m.cacheSize
			if readSize > int64(m.reader.Buffered()) {
				readSize = int64(m.reader.Buffered())
			}
			buffer := make([]byte, readSize)
			size, err := m.reader.Read(buffer)
			if err != nil {
				return "", err
			}
			//Two consecutive reads 0 bytes, return io.ErrNoProgress
			//Read() will read up to len(p) into p, when possible.
			//After a Read() call, n may be less then len(p).
			//Upon error, Read() may still return n bytes in buffer p. For instance, reading from a TCP socket that is abruptly closed. Depending on your use, you may choose to keep the bytes in p or retry.
			//When a Read() exhausts available data, a reader may return a non-zero n and err=io.EOF. However, depending on implementation, a reader may choose to return a non-zero n and err = nil at the end of stream. In that case, any subsequent reads must return n=0, err=io.EOF.
			//Lastly, a call to Read() that returns n=0 and err=nil does not mean EOF as the next call to Read() may return more data.
			if size <= 0 {
				retry++
				if retry > maxConsecutiveEmptyReads {
					return "", io.ErrNoProgress
				}
				time.Sleep(time.Millisecond * 10)
			} else {
				m.cacheSize += int64(size)
				m.cache.Write(buffer)
			}
		}
		result := m.cache.Bytes()[4:]
		m.cache.Reset()
		m.cacheSize = 0
		return string(result), nil
	}

	// 读取消息真正的内容
	pack := make([]byte, int(4+length))
	size, err := m.reader.Read(pack)
	if err != nil {
		return "", err
	}
	if size == 0 {
		return "", io.ErrNoProgress
	}
	return string(pack[4:]), nil
}

```

### Core Architecture Module: `api/eventlog/util/streamserver.go`
```
// Copyright (C) 2014-2018 Goodrain Co., Ltd.
// RAINBOND, Application Management Platform

// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU General Public License as published by
// the Free Software Foundation, either version 3 of the License, or
// (at your option) any later version. For any non-GPL usage of Rainbond,
// one or multiple Commercial Licenses authorized by Goodrain Co., Ltd.
// must be obtained first.

// This program is distributed in the hope that it will be useful,
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
// GNU General Public License for more details.

// You should have received a copy of the GNU General Public License
// along with this program. If not, see <http://www.gnu.org/licenses/>.

package util

import (
	"net"
	"sync"
	"time"

	"golang.org/x/net/context"
)

type Config struct {
	PacketSendChanLimit    uint32 // the limit of packet send channel
	PacketReceiveChanLimit uint32 // the limit of packet receive channel
}

type Server struct {
	config    *Config         // server configuration
	callback  ConnCallback    // message callbacks in connection
	exitChan  chan struct{}   // notify all goroutines to shutdown
	waitGroup *sync.WaitGroup // wait for all goroutines
	ctx       context.Context
}

// NewServer creates a server
func NewServer(config *Config, callback ConnCallback, ctx context.Context) *Server {
	return &Server{
		config:    config,
		callback:  callback,
		exitChan:  make(chan struct{}),
		waitGroup: &sync.WaitGroup{},
		ctx:       ctx,
	}
}

// Start starts service
func (s *Server) Start(listener *net.TCPListener, acceptTimeout time.Duration) {
	s.waitGroup.Add(1)
	defer func() {
		listener.Close()
		s.waitGroup.Done()
	}()

	for {
		select {
		case <-s.exitChan:
			return
		default:
		}
		listener.SetDeadline(time.Now().Add(acceptTimeout))
		conn, err := listener.AcceptTCP()
		if err != nil {
			continue
		}
		s.waitGroup.Add(1)
		go func() {
			newConn(conn, s, s.ctx).Do()
			s.waitGroup.Done()
		}()
	}
}

// Stop stops service
func (s *Server) Stop() {
	close(s.exitChan)
	s.waitGroup.Wait()
}

```

### Core Architecture Module: `api/handler/vm_snapshot_lifecycle.go`
```
package handler

import (
	"context"
	"errors"

	ctxutil "github.com/goodrain/rainbond/api/util/ctx"
	"github.com/goodrain/rainbond/pkg/vmrestore"
	"github.com/jinzhu/gorm"
	kubevirtv1 "kubevirt.io/api/core/v1"
)

func (s *ServiceAction) snapshotService(ctx context.Context, serviceID string) (*vmrestore.SnapshotEngine, vmrestore.Scope, error) {
	if serviceID == "" {
		return nil, vmrestore.Scope{}, vmrestore.ErrInternalAttribute
	}
	if s.snapshotEngineFactory != nil {
		engine, scope, err := s.snapshotEngineFactory(serviceID)
		if err == nil {
			err = snapshotContextScope(ctx, serviceID, scope)
		}
		if err == nil && engine == nil {
			err = vmrestore.ErrReferenceUnavailable
		}
		return engine, scope, err
	}
	scope, err := s.snapshotScope(ctx, serviceID)
	if err != nil {
		return nil, scope, err
	}
	manager := s.getDBManager()
	if s.kubevirtClient == nil || s.kubeClient == nil || manager.DB() == nil {
		return nil, scope, vmrestore.ErrReferenceUnavailable
	}
	store := vmrestore.NewStore(manager.DB())
	dynamicClient := s.kubevirtClient.DynamicClient()
	resolver := vmrestore.NewResolver(store, s.kubeClient, dynamicClient)
	backend := vmrestore.NewKubeSnapshotBackend(resolver, s.kubevirtClient)
	engine := vmrestore.NewSnapshotEngine(store, backend)
	engine.Identity = &vmrestore.SnapshotFirmwareMaterializer{Store: store, Dynamic: dynamicClient, ProveStartup: func(ctx context.Context, scope vmrestore.Scope, vm *kubevirtv1.VirtualMachine, firmware string) (vmrestore.RestoreStartupPolicy, error) {
		selection, err := store.ReadRestoredRuntimeSelection(ctx, resolver, scope)
		if err != nil {
			return vmrestore.RestoreStartupPolicy{}, err
		}
		if selection != nil {
			if selection.Startup.FirmwareUUID != firmware {
				return vmrestore.RestoreStartupPolicy{}, vmrestore.ErrConflict
			}
			wanted, err := vmrestore.ProjectRestoredRuntime(ctx, s.kubeClient, vm, *selection)
			if err != nil {
				return vmrestore.RestoreStartupPolicy{}, err
			}
			if !vmrestore.RuntimeVMMatches(vm, wanted) {
				return vmrestore.RestoreStartupPolicy{}, vmrestore.ErrConflict
			}
			return selection.Startup, nil
		}
		return store.ReadVMStartup(ctx, s.kubeClient, scope, vm)
	}}
	return engine, scope, nil
}

// snapshotScope resolves ownership without depending on the Kubernetes runtime.
func (s *ServiceAction) snapshotScope(ctx context.Context, serviceID string) (vmrestore.Scope, error) {
	scope := vmrestore.Scope{}
	manager := s.getDBManager()
	if manager == nil {
		return scope, vmrestore.ErrReferenceUnavailable
	}
	service, err := manager.TenantServiceDao().GetServiceByID(serviceID)
	if err != nil {
		if errors.Is(err, gorm.ErrRecordNotFound) {
			err = vmrestore.ErrNotFound
		}
		return scope, err
	}
	if service == nil || service.ServiceID != serviceID || !service.IsVM() {
		return scope, vmrestore.ErrNotFound
	}
	if err := snapshotContextScope(ctx, serviceID, vmrestore.Scope{TenantID: service.TenantID, ServiceID: service.ServiceID}); err != nil {
		return scope, err
	}
	tenant, err := manager.TenantDao().GetTenantByUUID(service.TenantID)
	if err != nil {
		if errors.Is(err, gorm.ErrRecordNotFound) {
			err = vmrestore.ErrNotFound
		}
		return scope, err
	}
	if tenant == nil || tenant.UUID != service.TenantID || tenant.Namespace == "" {
		return scope, vmrestore.ErrCorrupt
	}
	scope = vmrestore.Scope{TenantID: service.TenantID, ServiceID: service.ServiceID, Namespace: tenant.Namespace}
	return scope, nil
}

// PrepareVMSnapshot reserves a bounded operation even when the VM is Running.
func (s *ServiceAction) PrepareVMSnapshot(ctx context.Context, serviceID string, request *VMSnapshotRequest) (*VMSnapshotStatus, error) {
	if request == nil {
		return nil, vmrestore.ErrSnapshotInvalid
	}
	engine, scope, err := s.snapshotService(ctx, serviceID)
	if err != nil {
		return nil, err
	}
	status, err := engine.Prepare(ctx, scope, *request)
	if err != nil {
		return nil, err
	}
	return &VMSnapshotStatus{SnapshotName: status.SnapshotName, SnapshotOperationDTO: &status}, nil
}

// ListVMSnapshots returns only safe managed Region DTOs.
func (s *ServiceAction) ListVMSnapshots(ctx context.Context, serviceID string, page, pageSize int) (vmrestore.SnapshotListDTO, error) {
	engine, scope, err := s.snapshotService(ctx, serviceID)
	if err != nil {
		return vmrestore.SnapshotListDTO{}, err
	}
	return engine.List(ctx, scope, page, pageSize)
}

// GetVMSnapshot never ACKs, starts a VM, releases a lock or performs cleanup.
func (s *ServiceAction) GetVMSnapshot(ctx context.Context, serviceID, name string) (vmrestore.SnapshotOperationDTO, error) {
	engine, scope, err := s.snapshotService(ctx, serviceID)
	if err != nil {
		return vmrestore.SnapshotOperationDTO{}, err
	}
	return engine.ByName(ctx, scope, name)
}

// VMSnapshotAction dispatches only explicit bounded commands, not arbitrary patches.
func (s *ServiceAction) VMSnapshotAction(ctx context.Context, serviceID, name, action string, request vmrestore.SnapshotActionRequest) (vmrestore.SnapshotOperationDTO, error) {
	engine, scope, err := s.snapshotService(ctx, serviceID)
	if err != nil {
		return vmrestore.SnapshotOperationDTO{}, err
	}
	current, err := engine.ByName(ctx, scope, name)
	if err != nil {
		return vmrestore.SnapshotOperationDTO{}, err
	}
	if request.OperationID != "" && request.OperationID != current.OperationID || request.CoreHash != "" && request.CoreHash != current.CoreHash {
		return vmrestore.SnapshotOperationDTO{}, vmrestore.ErrConflict
	}
	request.OperationID = current.OperationID
	request.CoreHash = current.CoreHash
	switch action {
	case "halt":
		return engine.Halt(ctx, scope, request)
	case "create":
		return engine.Create(ctx, scope, request)
	case "resume":
		return engine.Resume(ctx, scope, request)
	case "finalize":
		return engine.Finalize(ctx, scope, request)
	case "cancel":
		return engine.Cancel(ctx, scope, request)
	case "delete":
		return engine.Delete(ctx, scope, request)
	default:
		return vmrestore.SnapshotOperationDTO{}, vmrestore.ErrSnapshotInvalid
	}
}

// snapshotContextScope rechecks the middleware tenant against DB-owned service identity.
// Legacy internal callers supply no HTTP context and still resolve their scope from DB.
func snapshotContextScope(ctx context.Context, serviceID string, scope vmrestore.Scope) error {
	if scope.ServiceID != serviceID || scope.TenantID == "" {
		return vmrestore.ErrInternalAttribute
	}
	if value := ctx.Value(ctxutil.ContextKey("tenant_id")); value != nil {
		tenantID, ok := value.(string)
		if !ok || tenantID == "" || tenantID != scope.TenantID {
			return vmrestore.ErrInternalAttribute
		}
	}
	return nil
}

```

### Core Architecture Module: `api/util/bcode/api_gateway.go`
```
package bcode

import "net/http"

// 定义错误码
const (
	// RouteNotFound 表示路由未找到错误码
	RouteNotFound = iota + 50001

	//RouteExists 标识路由已存在
	RouteExists
	// RouteUpdateError 表示路由更新错误码
	RouteUpdateError

	// RouteCreateError 表示路由创建错误码
	RouteCreateError

	// RouteCreateErrorPortExists 表示路由创建错误码
	RouteCreateErrorPortExists

	// RouteDeleteError 表示路由删除错误码
	RouteDeleteError

	// ServiceNotFound 表示服务未找到错误码
	ServiceNotFound

	// ServiceUpdateError 表示服务更新错误码
	ServiceUpdateError

	// ServiceCreateError 表示服务创建错误码
	ServiceCreateError

	// ServiceDeleteError 表示服务删除错误码
	ServiceDeleteError

	// CertNotFound 表示证书未找到错误码
	CertNotFound

	// K8sSecretCreateError 表示创建 Kubernetes 密钥错误码
	K8sSecretCreateError

	// K8sGetSecretError 表示获取 Kubernetes 密钥错误码
	K8sGetSecretError

	// K8sDeleteSecretError 表示删除 Kubernetes 密钥错误码
	K8sDeleteSecretError

	// APISixCreateCertError 表示创建 APISix 证书错误码
	APISixCreateCertError

	// APISixDeleteCertError 表示删除 APISix 证书错误码
	APISixDeleteCertError

	// APISixCertNotFound 表示 APISix 证书未找到错误码
	APISixCertNotFound

	// APISixCertUpdateError 表示更新 APISix 证书错误码
	APISixCertUpdateError

	// APISixCertDomainConflict 表示证书域名冲突错误码
	APISixCertDomainConflict
)

var (
	// ErrRouteNotFound 表示路由未找到错误
	ErrRouteNotFound = newByMessage(http.StatusNotFound, RouteNotFound, "route not found")

	// ErrRouteExist 标识路由已存在
	ErrRouteExist = newByMessage(http.StatusBadRequest, RouteExists, "route already exists")

	// ErrRouteUpdate 表示路由更新错误
	ErrRouteUpdate = newByMessage(http.StatusBadRequest, RouteUpdateError, "route update error, please check parameters")

	ErrPortExists = newByMessage(http.StatusBadRequest, RouteCreateErrorPortExists, "port is already in use, please use a different port")

	// ErrRouteCreate 表示路由创建错误
	ErrRouteCreate = newByMessage(http.StatusBadRequest, RouteCreateError, "route creation error, please check parameters")

	// ErrRouteDelete 表示路由删除错误
	ErrRouteDelete = newByMessage(http.StatusBadRequest, RouteDeleteError, "route delete error")

	// ErrServiceUpdate 表示服务更新错误
	ErrServiceUpdate = newByMessage(http.StatusBadRequest, ServiceUpdateError, "service update error")

	// ErrServiceCreate 表示服务创建错误
	ErrServiceCreate = newByMessage(http.StatusBadRequest, ServiceCreateError, "service create error")

	// ErrServiceDelete 表示服务删除错误
	ErrServiceDelete = newByMessage(http.StatusBadRequest, ServiceDeleteError, "service delete error")

	// ErrCertNotFound 表示证书未找到错误
	ErrCertNotFound = newByMessage(http.StatusNotFound, CertNotFound, "cert not found")

	// ErrorK8sSecretCreate 表示创建 Kubernetes 密钥错误
	ErrorK8sSecretCreate = newByMessage(http.StatusBadRequest, K8sSecretCreateError, "k8s secret create error")

	// ErrorK8sGetSecret 表示获取 Kubernetes 密钥错误
	ErrorK8sGetSecret = newByMessage(http.StatusBadRequest, K8sGetSecretError, "k8s get secret error")

	// ErrorK8sDeleteSecret 表示删除 Kubernetes 密钥错误
	ErrorK8sDeleteSecret = newByMessage(http.StatusBadRequest, K8sDeleteSecretError, "k8s delete secret error")

	// ErrorAPISixCreateCert 表示创建 APISix 证书错误
	ErrorAPISixCreateCert = newByMessage(http.StatusBadRequest, APISixCreateCertError, "apisix create cert error")

	// ErrorAPISixDeleteCert 表示删除 APISix 证书错误
	ErrorAPISixDeleteCert = newByMessage(http.StatusBadRequest, APISixDeleteCertError, "apisix delete cert error")

	// ErrorAPISixCertNotFound 表示 APISix 证书未找到错误
	ErrorAPISixCertNotFound = newByMessage(http.StatusNotFound, APISixCertNotFound, "apisix cert not found")

	// ErrorAPISixCertUpdateError 表示更新 APISix 证书错误
	ErrorAPISixCertUpdateError = newByMessage(http.StatusBadRequest, APISixCertUpdateError, "apisix cert update error")

	// ErrorAPISixCertDomainConflict 表示证书域名冲突错误
	ErrorAPISixCertDomainConflict = newByMessage(http.StatusBadRequest, APISixCertDomainConflict, "certificate domain already exists in another namespace")
)

```

### Core Architecture Module: `api/util/bcode/application.go`
```
package bcode

// tenant application 11000~11099
var (
	//ErrApplicationNotFound -
	ErrApplicationNotFound = newByMessage(404, 11001, "application not found")
	//ErrApplicationExist -
	ErrApplicationExist = newByMessage(400, 11002, "application already exist")
	//ErrCreateNeedCorrectAppID -
	ErrCreateNeedCorrectAppID = newByMessage(404, 11003, "create service need correct application ID")
	//ErrUpdateNeedCorrectAppID -
	ErrUpdateNeedCorrectAppID = newByMessage(404, 11004, "update service need correct application ID")
	//ErrDeleteDueToBindService -
	ErrDeleteDueToBindService = newByMessage(400, 11005, "the application cannot be deleted because there are bound services")
	// ErrK8sServiceNameExists -
	ErrK8sServiceNameExists = newByMessage(400, 11006, "kubernetes service name already exists")
	// ErrInvalidHelmAppValues -
	ErrInvalidHelmAppValues = newByMessage(400, 11007, "invalid helm app values")
	// ErrInvalidGovernanceMode -
	ErrInvalidGovernanceMode = newByMessage(400, 11008, "invalid governance mode")
	// ErrControlPlaneNotInstall -
	ErrControlPlaneNotInstall = newByMessage(400, 11009, "control plane not install")
	// ErrInvaildK8sApp -
	ErrInvaildK8sApp = newByMessage(400, 11010, "invalid k8s app name")
	// ErrK8sAppExists -
	ErrK8sAppExists = newByMessage(400, 11011, "k8s app name exists")
)

// app config group 11100~11199
var (
	//ErrApplicationConfigGroupExist -
	ErrApplicationConfigGroupExist = newByMessage(400, 11101, "application config group already exist")
	//ErrConfigGroupServiceExist -
	ErrConfigGroupServiceExist = newByMessage(400, 11102, "config group under this service already exists")
	//ErrConfigItemExist -
	ErrConfigItemExist = newByMessage(400, 11103, "config item under this config group already exist")
	//ErrServiceNotFound -
	ErrServiceNotFound = newByMessage(404, 11104, "this service ID cannot be found under this application")
)

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #2685** (2026-08-28): **🐞 反馈问题：rbd-init-probe镜像是否有地方可以配置自定义镜像仓库**
  *Symptoms*: ### 请先确认以下事项：  - [x] 请务必查看[常见问题](https://www.rainbond.com/docs/faq)和[故障排除](https://www.rainbond.com/docs/troubleshooting) - [x] 在 [issues](https://github.com/goodrain/rainbond/issues) 页面搜索过问题（包括已关闭的 issue），但未能找到解决方法 - [x] Rainbond 已升级到 [最新版本](https://github.com/goodrain/rainbond/releases)  ### 问题描述  我于离线环境（k3s）使用helm方式安装rainbond，在对应value内定义了私有镜像仓库地址，使用helm install之后正常安装，服务正常启动。但是在执行ram应用包导入之后发现部分服务会去拉取registry.cn-hangzhou.aliyuncs.com/goodrain/rbd-init-probe:v6.9.7-release镜像，此镜像地址是否有办法修改为自定义镜像仓库地址  ### 该问题是否可以稳定重现？  可重现  ### 重现步骤  1、离线环境（k3s）使用helm方式安装rainbond，在对应value内定义了私有镜像仓库地址，使用helm install安装。2、执行ram应用包导入  ### 截图  无  ### 日志  无  ### 期望结果  可自定义修改pre镜像的地址  ### 解决方案（可选）  _No response_  ### 操作系统 && Rainbond 版本  ubuntu22.04，k8s1.26.7 rainbond 6.9.7  ### 是否愿意提交 PR 解决该问题？  - [ ] 我愿意提交 PR 来解决该问题
  **Post-Mortem & Fix Analysis**:
  > @qaqwx  ```bash kubectl edit rbdcomponent -n rbd-system rbd-worker  spec:   env:   - name: PROBE_MESH_IMAGE_NAME     value: xxx/rbd-init-probe:v6.9.8-release ```

- **Issue #2665** (2026-08-17): **Cross-enterprise tenant IDOR in the region API server: any valid region API token can read (and, by the same code path, modify) any other enterprise's tenant resources on a shared multi-tenant Rainbond region**
  *Symptoms*: ### 请先确认以下事项：  - [x] 请务必查看[常见问题](https://www.rainbond.com/docs/faq)和[故障排除](https://www.rainbond.com/docs/troubleshooting) - [x] 在 [issues](https://github.com/goodrain/rainbond/issues) 页面搜索过问题（包括已关闭的 issue），但未能找到解决方法 - [x] Rainbond 已升级到 [最新版本](https://github.com/goodrain/rainbond/releases)  ### 问题描述  version: v3.6.1 (HEAD 6998ca3d726b06bc6c5c5dd69cf4be2f9e413d42)  ## Summary  Rainbond's region API server (the Kubernetes-cluster-facing HTTP API built from `cmd/api`) is explicitly designed to be shared by multiple enterprises (tracked as `EID` in the schema) on a single region, each owning one or more "tenants" (internal workspaces, identified by a human-chosen `tenant_name`). Every issued API token is likewise recorded with the owning enterprise's `EID`. However, the token-validation function (`CheckToken`) only checks validity period and a broad "API class" (`ALLPOWER` / `SERVERSOURCE` / `NODEMANAGER`); it never reads or compares the token's `EID`. Separately, the tenant-resolution middleware (`InitTenant`) resolves whatever `tenant_name` appears in the URL path via a completely global, unscoped database lookup, with no cross-check against the calling token's owning enterprise at all.  The net effect: any valid region API token, regardless of which enterprise it was issued to, can be used against any other enterprise's `tenant_name` in the URL path, and the request will be treated as authorized for that tenant. On a region shared by multiple enterprises (the exact scenario thi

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

### Incident Patch 1: `c2652402` (2026-12-08)
**Commit Message**: fix(cnb): verify legacy catalog when compiled defaults are used (#2796)

A legacy-bootstrap release has no manifest or lock, so every language
was reported unknown and automatic default builds failed with
"capability is unknown" in builder, console and UI.

Treat the legacy catalog as verified exactly when the final configuration
uses the compiled default images (or their offline goodrain.me copies).
Any CNB_BUILDER_IMAGE / CNB_RUN_IMAGE override keeps the state unknown,
and digest-pinned releases are unchanged.

Signed-off-by: yangkaa <[REDACTED_EMAIL]>

**File**: `builder/build/cnb/automatic_default_test.go` (modified, +25/-8)
```diff
@@ -137,14 +137,6 @@ func TestGeneratedRuntimeCapabilitiesDriveActualAutomaticSelection(t *testing.T)
 	t.Setenv("CNB_BUILDER_IMAGE", "")
 	t.Setenv("CNB_RUN_IMAGE", "")
 	capabilities := RuntimeCapabilities()
-	if constants.CNBReleaseManifestSHA256 == "" || constants.CNBReleaseLockSHA256 == "" {
-		for key, value := range capabilities.Languages {
-			if value.State != "unknown" || value.Identity != "" {
-				t.Fatalf("legacy %s was attested: %+v", key, value)
-			}
-		}
-		return
-	}
 	for _, lang := range []code.Lang{code.JavaMaven, code.Nodejs, code.Python, code.Golang, code.NetCore, code.PHP} {
 		rule := versionPolicyRules[lang]
 		capability := capabilities.Languages[rule.policyKey]
@@ -342,3 +334,28 @@ func TestAutomaticNodeDefaultStillRejectsForbiddenOrMissingDefault(t *testing.T)
 		t.Fatalf("explicit current selection remains forbidden: %v", err)
 	}
 }
+
+// A legacy release trusts only its compiled default images; an operator override
+// of either image leaves the catalog unknown so automatic defaults stay blocked.
+func TestLegacyReleaseVerifiesOnlyCompiledDefaultImages(t *testing.T) {
+	if constants.CNBReleaseVersion != cnbruntime.LegacyRelease {
+		t.Skip("generated release pins images by digest")
+	}
+	t.Setenv("CNB_BUILDER_IMAGE", "")
+	t.Setenv("CNB_RUN_IMAGE", "")
+	for key, value := range RuntimeCapabilities().Languages {
+		if value.State != "verified" || value.Identity == "" {
+			t.Fatalf("legacy %s with compiled defaults must be verified: %+v", key, value)
+		}
+	}
+	for _, env := range []string{"CNB_BUILDER_IMAGE", "CNB_RUN_IMAGE"} {
+		t.Run(env, func(t *testing.T) {
+			t.Setenv(env, "custom.example/changed:mutable")
+			for key, value := range RuntimeCapabilities().Languages {
+				if value.State != "unknown" || value.Identity != "" {
+					t.Fatalf("legacy %s with %s override must stay unknown: %+v", key, env, value)
+				}
+			}
+		})
+	}
+}
```

**File**: `builder/build/cnb/config.go` (modified, +21/-21)
```diff
@@ -42,12 +42,7 @@ func GetCNBBuilderImage() string {
 	if v := os.Getenv("CNB_BUILDER_IMAGE"); v != "" {
 		return v
 	}
-	if isOfflineMode() {
-		img := path.Join(builder.REGISTRYDOMAIN, cnbBuilderShortName)
-		logrus.Infof("Offline mode: using CNB builder image from internal registry: %s", img)
-		return img
-	}
-	return DefaultCNBBuilder
+	return defaultImage(DefaultCNBBuilder, cnbBuilderShortName)
 }
 
 // GetCNBRunImage returns the CNB run image reference.
@@ -56,25 +51,35 @@ func GetCNBRunImage() string {
 	if v := os.Getenv("CNB_RUN_IMAGE"); v != "" {
 		return v
 	}
+	return defaultImage(DefaultCNBRunImage, cnbRunShortName)
+}
+
+// defaultImage is the compiled default image, or its internal registry copy in
+// offline mode. Env overrides are applied by the callers.
+func defaultImage(online, shortName string) string {
 	if isOfflineMode() {
-		img := path.Join(builder.REGISTRYDOMAIN, cnbRunShortName)
-		logrus.Infof("Offline mode: using CNB run image from internal registry: %s", img)
+		img := path.Join(builder.REGISTRYDOMAIN, shortName)
+		logrus.Infof("Offline mode: using CNB image from internal registry: %s", img)
 		return img
 	}
-	return DefaultCNBRunImage
+	return online
+}
+
+// defaultImagesForLanguage returns the compiled defaults the final configuration
+// is expected to use when no env override is set.
+func defaultImagesForLanguage(lang code.Lang) (string, string) {
+	if lang == code.PHP {
+		return defaultImage(DefaultPHPCNBBuilder, phpBuilderShortName), defaultImage(DefaultPHPCNBRunImage, phpRunShortName)
+	}
+	return defaultImage(DefaultCNBBuilder, cnbBuilderShortName), defaultImage(DefaultCNBRunImage, cnbRunShortName)
 }
 
 func GetCNBBuilderImageForLanguage(lang code.Lang) string {
 	if lang == code.PHP {
 		if v := os.Getenv("CNB_BUILDER_IMAGE"); v != "" {
 			return v
 		}
-		if isOfflineMode() {
-			img := path.Join(builder.REGISTRYDOMAIN, phpBuilderShortName)
-			logrus.Infof("Offline mode: using PHP CNB builder image from internal registry: %s", img)
-			return img
-		}
-		return DefaultPHPCNBBuilder
+		return defaultImage(DefaultPHPCNBBuilder, phpBuilderShortName)
 	}
 	return GetCNBBuilderImage()
 }
@@ -84,12 +89,7 @@ func GetCNBRunImageForLanguage(lang code.Lang) string {
 		if v := os.Getenv("CNB_RUN_IMAGE"); v != "" {
 			return v
 		}
-		if isOfflineMode() {
-			img := path.Join(builder.REGISTRYDOMAIN, phpRunShortName)
-			logrus.Infof("Offline mode: using PHP CNB run image from internal registry: %s", img)
-			return img
-		}
-		return DefaultPHPCNBRunImage
+		return defaultImage(DefaultPHPCNBRunImage, phpRunShortName)
 	}
 	return GetCNBRunImage()
 }
```

**File**: `builder/build/cnb/runtime_capabilities.go` (modified, +15/-4)
```diff
@@ -11,22 +11,33 @@ func RuntimeCapabilities() cnbruntime.Capabilities {
 	expected, actual := map[string]cnbruntime.Images{}, map[string]cnbruntime.Images{}
 	for key := range cnbruntime.CompiledCatalog() {
 		lang := code.Nodejs
-		images := cnbruntime.Images{Builder: constants.CNBBuilderImage, Run: constants.CNBRunImage}
 		if key == "php" {
 			lang = code.PHP
-			images = cnbruntime.Images{Builder: constants.PHPCNBBuilderImage, Run: constants.PHPCNBRunImage}
 		}
-		expected[key] = images
+		expected[key] = expectedImages(key)
 		actual[key] = cnbruntime.Images{Builder: GetCNBBuilderImageForLanguage(lang), Run: GetCNBRunImageForLanguage(lang)}
 	}
 	return cnbruntime.New(constants.CNBReleaseVersion, constants.CNBReleaseManifestSHA256, constants.CNBReleaseLockSHA256, cnbruntime.CompiledCatalog(), expected, actual)
 }
 
-func runtimeCapabilityForImages(key, builderImage, runImage string) cnbruntime.Language {
+// expectedImages is what a release binds its catalog to: generated digest pins
+// for a real release, or the compiled defaults (offline copies included) for a
+// legacy release.
+func expectedImages(key string) cnbruntime.Images {
+	lang := code.Nodejs
 	images := cnbruntime.Images{Builder: constants.CNBBuilderImage, Run: constants.CNBRunImage}
 	if key == "php" {
+		lang = code.PHP
 		images = cnbruntime.Images{Builder: constants.PHPCNBBuilderImage, Run: constants.PHPCNBRunImage}
 	}
+	if constants.CNBReleaseVersion == cnbruntime.LegacyRelease {
+		images.Builder, images.Run = defaultImagesForLanguage(lang)
+	}
+	return images
+}
+
+func runtimeCapabilityForImages(key, builderImage, runImage string) cnbruntime.Language {
+	images := expectedImages(key)
 	return cnbruntime.New(constants.CNBReleaseVersion, constants.CNBReleaseManifestSHA256, constants.CNBReleaseLockSHA256,
 		map[string]cnbruntime.Language{key: cnbruntime.CompiledCatalog()[key]}, map[string]cnbruntime.Images{key: images},
 		map[string]cnbruntime.Images{key: {Builder: builderImage, Run: runImage}}).Languages[key]
```

**File**: `util/cnbruntime/capabilities.go` (modified, +26/-4)
```diff
@@ -11,6 +11,10 @@ import (
 	"github.com/goodrain/rainbond/util/constants"
 )
 
+// LegacyRelease marks binaries that compile their CNB catalog and images in
+// directly, without a generated release manifest and lock.
+const LegacyRelease = "legacy-bootstrap"
+
 type Images struct {
 	Builder string `json:"builder"`
 	Run     string `json:"run"`
@@ -36,21 +40,39 @@ type Capabilities struct {
 // New compares the final configured image references with the generated expected
 // pins. Registry aliases are equivalent only when their immutable digests agree.
 // ManifestSHA256 is the platform_sync semantic snapshot identity, not a raw file hash.
+//
+// A legacy release has no manifest or lock. Its catalog was compiled together
+// with its default images, so it is verified exactly when the final
+// configuration still uses those compiled defaults; any override stays unknown.
 func New(release, manifest, lock string, catalog map[string]Language, expected, actual map[string]Images) Capabilities {
 	result := Capabilities{Version: 1, ReleaseVersion: release, ManifestSHA256: manifest, LockSHA256: lock, Languages: map[string]Language{}}
+	legacy := release == LegacyRelease && manifest == "" && lock == ""
 	for key, value := range catalog {
 		value.Versions = append([]constants.CNBVersion{}, value.Versions...)
 		value.SupportedArchitectures = append([]string{}, value.SupportedArchitectures...)
 		value.State, value.Identity = "unknown", ""
 		value.BuilderDigest, value.RunDigest = digest(actual[key].Builder), digest(actual[key].Run)
-		if validSHA(manifest) && validSHA(lock) && value.BuilderDigest != "" && value.RunDigest != "" &&
-			value.BuilderDigest == digest(expected[key].Builder) && value.RunDigest == digest(expected[key].Run) {
-			value.State = "verified"
-			encoded, _ := json.Marshal(struct {
+		var encoded []byte
+		switch {
+		case legacy:
+			if actual[key].Builder != "" && actual[key].Run != "" && actual[key] == expected[key] {
+				encoded, _ = json.Marshal(struct {
+					Release  string
+					Key      string
+					Images   Images
+					Language Language
+				}{release, key, actual[key], value})
+			}
+		case validSHA(manifest) && validSHA(lock) && value.BuilderDigest != "" && value.RunDigest != "" &&
+			value.BuilderDigest == digest(expected[key].Builder) && value.RunDigest == digest(expected[key].Run):
+			encoded, _ = json.Marshal(struct {
 				Manifest, Lock string
 				Key            string
 				Language       Language
 			}{manifest, lock, key, value})
+		}
+		if encoded != nil {
+			value.State = "verified"
 			hash := sha256.Sum256(encoded)
 			value.Identity = hex.EncodeToString(hash[:])
 		}
```

**File**: `util/cnbruntime/capabilities_test.go` (modified, +20/-0)
```diff
@@ -39,3 +39,23 @@ func TestCapabilitiesBindActualImageDigestsAndSemanticReleaseIdentity(t *testing
 		}
 	}
 }
+
+func TestLegacyReleaseVerifiesCompiledDefaultImagesOnly(t *testing.T) {
+	catalog := map[string]Language{"nodejs": {Versions: []constants.CNBVersion{{Version: "24.13.0", Default: true}}}}
+	defaults := map[string]Images{"nodejs": {Builder: "registry.example/goodrain/builder:1", Run: "registry.example/goodrain/run:1"}}
+	verified := New(LegacyRelease, "", "", catalog, defaults, defaults).Languages["nodejs"]
+	if verified.State != "verified" || len(verified.Identity) != 64 {
+		t.Fatalf("legacy defaults must be verified: %+v", verified)
+	}
+	moved := New(LegacyRelease, "", "", catalog, defaults, map[string]Images{"nodejs": {Builder: "registry.example/goodrain/builder:2", Run: defaults["nodejs"].Run}}).Languages["nodejs"]
+	if moved.State != "unknown" || moved.Identity != "" {
+		t.Fatalf("legacy override must stay unknown: %+v", moved)
+	}
+	if other := New("v6.13.0", "", "", catalog, defaults, defaults).Languages["nodejs"]; other.State != "unknown" {
+		t.Fatalf("a non-legacy release without hashes must stay unknown: %+v", other)
+	}
+	changed := New(LegacyRelease, "", "", catalog, defaults, map[string]Images{"nodejs": {Builder: "registry.example/goodrain/builder:1", Run: "registry.example/goodrain/run:1"}}).Languages["nodejs"]
+	if changed.Identity != verified.Identity {
+		t.Fatal("legacy identity must be deterministic")
+	}
+}
```

---

### Incident Patch 2: `eacb5911` (2026-12-07)
**Commit Message**: feat: bind native Console OS security evidence

Signed-off-by: 张启航 <[REDACTED_EMAIL]>

**File**: `.github/workflows/cnb-os-native-source-check.yml` (added, +15/-0)
```diff
@@ -0,0 +1,15 @@
+name: Console OS native evidence source checks
+'on':
+  push:
+    branches: [codex/public-source-check-20261207-os-evidence]
+    paths: [.github/workflows/cnb-os-native-source-check.yml]
+permissions:
+  contents: read
+concurrency:
+  group: console-os-native-source-check
+  cancel-in-progress: false
+jobs:
+  source-check:
+    uses: ./.github/workflows/normal-public-source-check.yml
+    with:
+      expected_source_sha: ${{ github.sha }}
```

**File**: `.github/workflows/release-v6.yml` (modified, +51/-2)
```diff
@@ -580,6 +580,7 @@ jobs:
 
       - name: Build and push to Docker Hub
         id: build
+        if: inputs.producer_context == ''
         uses: docker/build-push-action@v6
         with:
           platforms: linux/${{ matrix.arch }}
@@ -602,9 +603,54 @@ jobs:
           tags: |
             rainbond/rainbond:${{ env.VERSION }}${{ env.IS_MULTI_ARCH == 'true' && format('-{0}', matrix.arch) || '' }}
 
+      - name: Build the exact image and export its original native source outputs
+        id: native-build
+        if: inputs.producer_context != ''
+        env:
+          GH_TOKEN: ${{ github.token }}
+          RELEASE_DESC: ${{ env.release_desc }}
+          VERSION: ${{ env.VERSION }}
+          IMAGE_VERSION: ${{ env.VERSION }}${{ env.IS_MULTI_ARCH == 'true' && format('-{0}', matrix.arch) || '' }}
+          BUILD_OUTPUTS: ${{ inputs.outputs }}
+          CACHE_FROM: type=registry,ref=rainbond/rainbond:buildcache-${{ matrix.arch }}-${{ hashFiles('Dockerfile', 'requirements.txt', 'scripts/install_openapi_client.sh') }}
+          CACHE_TO: type=registry,ref=rainbond/rainbond:buildcache-${{ matrix.arch }}-${{ hashFiles('Dockerfile', 'requirements.txt', 'scripts/install_openapi_client.sh') }},mode=max,image-manifest=true,oci-mediatypes=true,ignore-error=true
+          RAINBOND_ERROR_REPORTING_DSN: ${{ secrets.RAINBOND_ERROR_REPORTING_DSN }}
+          RAINBOND_ERROR_REPORTING_FRONTEND_DSN: ${{ secrets.RAINBOND_ERROR_REPORTING_FRONTEND_DSN }}
+          RAINBOND_ERROR_REPORTING_CONSOLE_DSN: ${{ secrets.RAINBOND_ERROR_REPORTING_CONSOLE_DSN }}
+          RAINBOND_ERROR_REPORTING_BACKEND_DSN: ${{ secrets.RAINBOND_ERROR_REPORTING_BACKEND_DSN }}
+        run: python3 .release-control/hack/release/console_native_export.py build --root source --metadata "$RUNNER_TEMP/native-metadata.json" --work "$RUNNER_TEMP/console-native-security-${{ matrix.arch }}"
+      - uses: actions/upload-artifact@ea165f8d65b6e75b540449e92b4886f43607fa02
+        if: inputs.producer_context != ''
+        id: os-captures
+        with:
+          name: console-native-security-data-${{ github.run_id }}-${{ github.run_attempt }}-${{ matrix.arch }}
+          path: ${{ runner.temp }}/console-native-security-${{ matrix.arch }}/captures/*.json
+          retention-days: 30
+          if-no-files-found: error
+      - name: Bind actual native capture file references
+        if: inputs.producer_context != ''
+        env:
+          OS_CAPTURE_ARTIFACT_ID: ${{ steps.os-captures.outputs.artifact-id }}
+          OS_CAPTURE_ARTIFACT_NAME: console-native-security-data-${{ github.run_id }}-${{ github.run_attempt }}-${{ matrix.arch }}
+        run: python3 .release-control/hack/release/console_native_export.py bind --work "$RUNNER_TEMP/console-native-security-${{ matrix.arch }}"
+      - uses: actions/upload-artifact@ea165f8d65b6e75b540449e92b4886f43607fa02
+        if: inputs.producer_context != ''
+        id: os-envelope
+        with:
+          name: console-native-security-${{ github.run_id }}-${{ github.run_attempt }}-${{ matrix.arch }}
+          path: ${{ runner.temp }}/console-native-security-${{ matrix.arch }}/envelope/*.json
+          retention-days: 30
+          if-no-files-found: error
+      - name: Attach original native OS capture to the original image part
+        if: inputs.producer_context != ''
+        env:
+          OS_ENVELOPE_ARTIFACT_ID: ${{ steps.os-envelope.outputs.artifact-id }}
+          OS_ENVELOPE_ARTIFACT_NAME: console-native-security-${{ github.run_id }}-${{ github.run_attempt }}-${{ matrix.arch }}
+        run: python3 .release-control/hack/release/console_native_export.py attach --metadata "$RUNNER_TEMP/native-metadata.json" --work "$RUNNER_TEMP/console-native-security-${{ matrix.arch }}"
+
       - name: Save image digest for Aliyun sync
         env:
-          IMAGE_DIGEST: ${{ steps.build.outputs.digest }}
+          IMAGE_DIGEST: ${{ inputs.producer_context != '' && steps.native-build.outputs.digest || steps.build.outputs.digest }}
         run: printf '%s\n' "$IMAGE_DIGEST" > "$RUNNER_TEMP/image-digest"
 
       - name: Upload image digest
@@ -619,7 +665,7 @@ jobs:
         if: inputs.producer_context != ''
         id: native-proof
         env:
-          BUILDX_DIGEST: ${{ steps.build.outputs.digest }}
+          BUILDX_DIGEST: ${{ inputs.producer_context != '' && steps.native-build.outputs.digest || steps.build.outputs.digest }}
         run: python3 .release-control/hack/release/release_build_proof.py record --context "$RUNNER_TEMP/release-context/context.json" --metadata "$RUNNER_TEMP/native-metadata.json" --output "$RUNNER_TEMP/native-parts"
       - uses: actions/upload-artifact@ea165f8d65b6e75b540449e92b4886f43607fa02
         if: inputs.producer_context != ''
@@ -628,6 +674,9 @@ jobs:
           path: ${{ runner.temp }}/native-parts/release-native-*.json
           retention-days: 30
           if-no-files-found: error
+      - name: Delete native payloads, temporary recipes and synthe
```

**File**: `hack/release/console-curl-package-policy.json` (added, +396/-0)
```diff
@@ -0,0 +1,396 @@
+{
+  "CVEs": [
+    "CVE-2026-12064",
+    "CVE-2026-8458"
+  ],
+  "lock_policy": {
+    "group": "curl",
+    "indexes": {
+      "amd64": {
+        "file": "curl-amd64-Packages.xz",
+        "repository_path": "main/binary-amd64/Packages.xz"
+      },
+      "arm64": {
+        "file": "curl-arm64-Packages.xz",
+        "repository_path": "main/binary-arm64/Packages.xz"
+      }
+    },
+    "inrelease_file": "curl-InRelease",
+    "key_file": "/usr/share/keyrings/debian-archive-keyring.gpg",
+    "official_repository": "https://deb.debian.org/debian trixie-backports",
+    "package_sets": {
+      "build": [
+        "curl",
+        "libcurl4t64",
+        "libnghttp3-9",
+        "libngtcp2-16",
+        "libngtcp2-crypto-ossl0",
+        "libcurl4-openssl-dev",
+        "libnghttp3-dev",
+        "libngtcp2-dev",
+        "libngtcp2-crypto-ossl-dev"
+      ],
+      "runtime": [
+        "curl",
+        "libcurl4t64",
+        "libnghttp3-9",
+        "libngtcp2-16",
+        "libngtcp2-crypto-ossl0"
+      ]
+    },
+    "packages": {
+      "amd64": [
+        {
+          "Architecture": "amd64",
+          "Depends": "libcurl4t64 (= 8.23.0-2~bpo13+1), libc6 (>= 2.34), zlib1g (>= 1:1.1.4)",
+          "Description": "command line tool for transferring data with URL syntax",
+          "Description-md5": "f83293d10df083ae6f7bb7d01642913c",
+          "Filename": "pool/main/c/curl/curl_8.23.0-2~bpo13+1_amd64.deb",
+          "Homepage": "https://curl.se/",
+          "Installed-Size": "527",
+          "Maintainer": "Debian Curl Maintainers <team+curl@tracker.debian.org>",
+          "Multi-Arch": "foreign",
+          "Package": "curl",
+          "Priority": "optional",
+          "Recommends": "bash-completion",
+          "SHA256": "7f3285e1f0045243b95aa77f41b042696381579a07d6a9ba5ff376d40cd1c903",
+          "Section": "web",
+          "Size": "295864",
+          "Version": "8.23.0-2~bpo13+1"
+        },
+        {
+          "Architecture": "amd64",
+          "Conflicts": "libcurl4-gnutls-dev, libssl1.0-dev",
+          "Depends": "libbrotli-dev, libcurl4t64 (= 8.23.0-2~bpo13+1), libidn2-dev, libkrb5-dev, libldap-dev, libnghttp2-dev, libnghttp3-dev (>= 1.11.0~), libngtcp2-crypto-ossl-dev (>= 1.16.0~), libngtcp2-dev (>= 1.16.0~), libpsl-dev, librtmp-dev, libssh2-1-dev, libssl-dev, libzstd-dev, zlib1g-dev",
+          "Description": "development files and documentation for libcurl (OpenSSL flavour)",
+          "Description-md5": "133120dd689c1a9785ccd7cd427dd344",
+          "Filename": "pool/main/c/curl/libcurl4-openssl-dev_8.23.0-2~bpo13+1_amd64.deb",
+          "Homepage": "https://curl.se/",
+          "Installed-Size": "2489",
+          "Maintainer": "Debian Curl Maintainers <team+curl@tracker.debian.org>",
+          "Multi-Arch": "same",
+          "Package": "libcurl4-openssl-dev",
+          "Priority": "optional",
+          "Provides": "libcurl-dev, libcurl-ssl-dev, libcurl3-dev, libcurl3-openssl-dev, libcurl4-dev",
+          "SHA256": "bbc44a5fa968e657a9b7f75ddcb5fd3e6d9acb3bb881476fdc4fdd0f18680a20",
+          "Section": "libdevel",
+          "Size": "572840",
+          "Source": "curl",
+          "Suggests": "dpkg-dev, libcurl4-doc, libidn-dev, pkgconf",
+          "Version": "8.23.0-2~bpo13+1"
+        },
+        {
+          "Architecture": "amd64",
+          "Breaks": "libcurl4 (<< 8.23.0-2~bpo13+1)",
+          "Conflicts": "libcurl3",
+          "Depends": "libnghttp3-9 (>= 1.11.0~), libngtcp2-16 (>= 1.20.0), libbrotli1 (>= 0.6.0), libc6 (>= 2.34), libgssapi-krb5-2 (>= 1.17), libidn2-0 (>= 2.0.0), libldap2 (>= 2.6.2), libnghttp2-14 (>= 1.50.0), libngtcp2-crypto-ossl0 (>= 1.22.0), libpsl5t64 (>= 0.16.0), libssh2-1t64 (>= 1.11.1), libssl3t64 (>= 3.5.0), libzstd1 (>= 1.5.5), zlib1g (>= 1:1.2.3.4)",
+          "Description": "easy-to-use client-side URL transfer library (OpenSSL flavour)",
+          "Description-md5": "f1c7f18aba2d8ab7a7e32acea1dc61e7",
+          "Filename": "pool/main/c/curl/libcurl4t64_8.23.0-2~bpo13+1_amd64.deb",
+          "Homepage": "https://curl.se/",
+          "Installed-Size": "1127",
+          "Maintainer": "Debian Curl Maintainers <team+curl@tracker.debian.org>",
+          "Multi-Arch": "same",
+          "Package": "libcurl4t64",
+          "Priority": "optional",
+          "Provides": "libcurl4 (= 8.23.0-2~bpo13+1)",
+          "Recommends": "ca-certificates",
+          "Replaces": "libcurl3, libcurl4",
+          "SHA256": "947e7da3e54561a81c4c8597fedf1b484ce3d71abea50c0fd630aa5600c91a8b",
+          "Section": "libs",
+          "Size": "441396",
+          "Source": "curl",
+          "Version": "8.23.0-2~bpo13+1"
+        },
+        {
+          "Architecture": "amd64",
+          "Depends": "libc6 (>= 2.14)",
+          "Description": "HTTP/3 mapping over QUIC and QPACK (library)",
+          "Description-md5": "a31982b29f83bb8f288135cfcd531be2",
+          "Filename": "pool/main/n/nghttp3/libnghttp3-9_1.1
```

**File**: `hack/release/console-ncurses-source-lock.json` (added, +48/-0)
```diff
@@ -0,0 +1,48 @@
+{
+  "schema": 1,
+  "source_package": "ncurses",
+  "source_version": "6.5+20250216-2",
+  "base_version": "6.5",
+  "base_patchdate": "20250216",
+  "source_directory": "ncurses-6.5-20250216",
+  "CVE": "CVE-2025-69720",
+  "archives": [
+    {
+      "name": "ncurses_6.5+20250216.orig.tar.gz",
+      "url": "https://deb.debian.org/debian/pool/main/n/ncurses/ncurses_6.5+20250216.orig.tar.gz",
+      "size": 3774714,
+      "sha256": "b37baafa436e7133bb12a185cb8f60e1599b1947e9f0181c76f3190acf28b6eb"
+    },
+    {
+      "name": "ncurses_6.5+20250216-2.debian.tar.xz",
+      "url": "https://deb.debian.org/debian/pool/main/n/ncurses/ncurses_6.5+20250216-2.debian.tar.xz",
+      "size": 50420,
+      "sha256": "546930a8992ae3325d8c38378f290265d969cf6333cfae9648ac6d69e1e8a8a6"
+    }
+  ],
+  "functional_patch_sha256": "8baa9ed0dce561fa07de34f87a945d8be9205ccf3a1192129be9e6c1113bb0c1",
+  "infocmp_c_before_sha256": "a409632f2ac61da2e6f91fb7dd4ffcb66d15391d746ef41a14be590050efb67f",
+  "infocmp_c_after_sha256": "43008ab6058b9325269d419de72eba36450227dcb3500845f4e33e6ca2cbd1b2",
+  "upstream_patch": {
+    "url": "https://invisible-island.net/archives/ncurses/6.5/ncurses-6.5-20251213.patch.gz",
+    "sha256": "2f5ddabe050a92d33b1351cb71c3c7cf12e2b6bd495dde0389aae89064412ece",
+    "signature_url": "https://invisible-island.net/archives/ncurses/6.5/ncurses-6.5-20251213.patch.gz.asc",
+    "signature_sha256": "ae5e933d44a7a4c2113f1fe1c6b394aad6caebd8b37fee11a4f943ea5cbf324c",
+    "key_sha256": "625ba6adbd01b26df703f58e444adc5db5878483483801970b0ef709825061b4",
+    "fingerprint": "19882D92DDA4C400C22C0D56CC2AF4472167BE03"
+  },
+  "reviewed_base_source_chain": {
+    "origin": "Debian trixie signed Sources",
+    "source_index_sha256": "b449439c113900c8607c1005f7a1ec0704d0f3b7376ba312b2150c79e4e4e06c",
+    "source_index_path": "main/source/Sources.xz",
+    "inrelease_sha256": "bfacad4ca61899ce20d4a0d439f29339f66541561b67506364efb88e27dee870",
+    "base_upstream_signature_currently_rechecked": false,
+    "archive_hashes_authenticated_by_signed_Debian_Source_index": true
+  },
+  "expected_debian_patches": [
+    "01-debian-no-ada-doc.diff",
+    "02-debian-backspace.diff",
+    "03-debian-ncursesconfig-omit-L.diff"
+  ],
+  "package_version_and_RCS_rewritten": false
+}
```

**File**: `hack/release/console-os-reference-components.json` (added, +926/-0)
```diff
@@ -0,0 +1,926 @@
+{
+  "signed_index_proof": "evidence/signed-index-verification.json",
+  "systemd": {
+    "amd64": {
+      "libsystemd0": {
+        "version": "257.13-1~deb13u1",
+        "deb_sha256": "ab0d4127b5e46e6f8c015a1db15a62ba9ae274cdefa150083adf90ada0600ea1",
+        "files": [
+          {
+            "path": "usr/lib/x86_64-linux-gnu/libsystemd.so.0.40.0",
+            "size": 1131784,
+            "mode": "0o644",
+            "uid": 0,
+            "gid": 0,
+            "type": "file",
+            "link_target": null,
+            "sha256": "c59f9015342de9c2dcb2decccb3d83218849fe3e4388c723a6528254fd7606f0",
+            "elf": {
+              "class": 2,
+              "byte_order": 1,
+              "machine": 62
+            },
+            "homed_marker_hits": [
+              "org.freedesktop.home1"
+            ]
+          }
+        ],
+        "package_fields": {
+          "Package": "libsystemd0",
+          "Version": "257.13-1~deb13u1",
+          "Source": "systemd",
+          "Architecture": "amd64",
+          "Depends": "libc6 (>= 2.39), libcap2 (>= 1:2.10)",
+          "Pre-Depends": null,
+          "Filename": "pool/main/s/systemd/libsystemd0_257.13-1~deb13u1_amd64.deb",
+          "SHA256": "ab0d4127b5e46e6f8c015a1db15a62ba9ae274cdefa150083adf90ada0600ea1"
+        }
+      },
+      "libudev1": {
+        "version": "257.13-1~deb13u1",
+        "deb_sha256": "5d41c284f5a93b05bc7d648b61a02dd2bb9ff05b2261ad1a8b7d96044a0cfa88",
+        "files": [
+          {
+            "path": "usr/lib/x86_64-linux-gnu/libudev.so.1.7.10",
+            "size": 280936,
+            "mode": "0o644",
+            "uid": 0,
+            "gid": 0,
+            "type": "file",
+            "link_target": null,
+            "sha256": "902fd5e300dacfd8f8292ce18fb8aca4775d67218cb44414a2a6fd89e09cc9a9",
+            "elf": {
+              "class": 2,
+              "byte_order": 1,
+              "machine": 62
+            },
+            "homed_marker_hits": []
+          }
+        ],
+        "package_fields": {
+          "Package": "libudev1",
+          "Version": "257.13-1~deb13u1",
+          "Source": "systemd",
+          "Architecture": "amd64",
+          "Depends": "libc6 (>= 2.38), libcap2 (>= 1:2.10)",
+          "Pre-Depends": null,
+          "Filename": "pool/main/s/systemd/libudev1_257.13-1~deb13u1_amd64.deb",
+          "SHA256": "5d41c284f5a93b05bc7d648b61a02dd2bb9ff05b2261ad1a8b7d96044a0cfa88"
+        }
+      },
+      "libsystemd-shared": {
+        "version": "257.13-1~deb13u1",
+        "deb_sha256": "2d349824e57f88507e2a33360610d8afc143a4ad5e80ee4bf8f37b826d6f37f9",
+        "files": [
+          {
+            "path": "usr/lib/x86_64-linux-gnu/systemd/libsystemd-core-257.so",
+            "size": 2455984,
+            "mode": "0o644",
+            "uid": 0,
+            "gid": 0,
+            "type": "file",
+            "link_target": null,
+            "sha256": "1f7ea1b1aae9272febf71b7a74321c85327c53f1b163016063e6d09bc2677fc5",
+            "elf": {
+              "class": 2,
+              "byte_order": 1,
+              "machine": 62
+            },
+            "homed_marker_hits": []
+          },
+          {
+            "path": "usr/lib/x86_64-linux-gnu/systemd/libsystemd-shared-257.so",
+            "size": 4451744,
+            "mode": "0o644",
+            "uid": 0,
+            "gid": 0,
+            "type": "file",
+            "link_target": null,
+            "sha256": "9f6f06ff4883d23eee5e628c625878e8bc7f60613e945e04ead7793ae969f37c",
+            "elf": {
+              "class": 2,
+              "byte_order": 1,
+              "machine": 62
+            },
+            "homed_marker_hits": [
+              "org.freedesktop.home1"
+            ]
+          }
+        ],
+        "package_fields": {
+          "Package": "libsystemd-shared",
+          "Version": "257.13-1~deb13u1",
+          "Source": "systemd",
+          "Architecture": "amd64",
+          "Depends": "libacl1 (>= 2.2.23), libaudit1 (>= 1:2.2.1), libblkid1 (>= 2.30.2), libc6 (>= 2.39), libcap2 (>= 1:2.10), libcrypt1 (>= 1:4.4.0), libmount1 (>= 2.30), libpam0g (>= 0.99.7.1), libseccomp2 (>= 2.4.1), libselinux1 (>= 3.1~), libssl3t64 (>= 3.4.0)",
+          "Pre-Depends": null,
+          "Filename": "pool/main/s/systemd/libsystemd-shared_257.13-1~deb13u1_amd64.deb",
+          "SHA256": "2d349824e57f88507e2a33360610d8afc143a4ad5e80ee4bf8f37b826d6f37f9"
+        }
+      },
+      "systemd-homed": {
+        "version": "257.13-1~deb13u1",
+        "deb_sha256": "8057d41992ef5da6344e19ec73411e451533b258102621556655780c1975a461",
+        "files": [
+          {
+            "path": "etc/systemd/homed.conf",
+            "size": 890,
+            "mode": "0o644",
+            "uid": 0,
+            "gid": 0,
+            "type": "file",
+            "link_target": null,
+            "sha256": "4ec3ffcb5776cc7f1e35a3ddeea93cb241a1784864b3d3e395510db1d2325247"
+          },
+  
```

**File**: `hack/release/console-os-source-helpers.json` (added, +25/-0)
```diff
@@ -0,0 +1,25 @@
+{
+  "curl": {
+    "build/os-security/install_curl.sh": "4012e52a211a620cb3d2d4d7606ad001759a96b2ef8d77ae5af7749cfc9c741c",
+    "build/os-security/verify_packages.py": "700048bfd69b761967ad747100d45312f9248bf8e24d609376739b344b03f2c0"
+  },
+  "ncurses": {
+    "build/ncurses-security/artifact.py": "bed143607acae1268d36079bfcd2036b7c8d0786d0d876048287a021a51ca35f",
+    "build/ncurses-security/build.sh": "847e659ca5b76878eb65128947f9528643d34384aad2a8406a0473c77ffbf8c9",
+    "build/ncurses-security/fetch_source.py": "6304cd9df0657586a0fbcc0bba269ffe31f689965a7d4f5d4f5eaa797cebdf71",
+    "build/ncurses-security/source-lock.json": "d829a2c6c752f5d0cdbb83340c864596a08b6dc109104355e6ceea389dabd079"
+  },
+  "sqlite": {
+    "build/sqlite-security/build.sh": "edc1071b8a4d5ab94bd2589e5c07366b9277f31b7078c1987019caaebabccabc",
+    "build/sqlite-security/fetch_source.py": "90c231d0d2a2ff2a0f6546fdbfd01a163e14101c4d81d370b27ca1ef65fecfde",
+    "build/sqlite-security/install_fixed.py": "c55b7e91d82922f1cbfe93352c860acf28eaf7b156ca4eae05286f9e2be3c139",
+    "build/sqlite-security/record_build.py": "8c4d7131985d7b07474a203e1dd882d019519ffe24835cfcb7d210f93afa07a4"
+  },
+  "util": {
+    "build/util-linux-security/artifact.py": "47da8624c7d37f9689a9a0361965e8fa0126c5949b5ea16775fe555f5ba3ad82",
+    "build/util-linux-security/baseline-components.json": "1fc14ef260675aa5cb90aff34a3a3b4f28baca0a4dcd2633adaa6bd1400999d2",
+    "build/util-linux-security/build.sh": "c48ff6ac378ce438da6e957b1c71d3caf48b78b7916a765f6b96435a7e1615ea",
+    "build/util-linux-security/upstream-signing-key.asc": "04538d71df1c7887fe82659baf38120509960060bf3831d93f0bd671bc4a8fda",
+    "build/util-linux-security/verify_source.py": "9c1ae5264c0aebba6ccbd4492343b8b1caeb91ee58025a8541f8e8d34034d8dc"
+  }
+}
```

**File**: `hack/release/console-security-probes/curl_identity.py` (added, +22/-0)
```diff
@@ -0,0 +1,22 @@
+"""Final readonly Curl CLI and benign library version mapping; no network request."""
+import ctypes
+import ctypes.util
+import hashlib
+import json
+import os
+from pathlib import Path
+import shutil
+import subprocess
+
+sha=lambda path:hashlib.sha256(Path(path).read_bytes()).hexdigest()
+assert Path(shutil.which('curl')).resolve()==Path('/usr/bin/curl').resolve()
+version=subprocess.check_output(['/usr/bin/curl','--version'],text=True).strip()
+assert version.split()[:2]==['curl','8.23.0']
+library=ctypes.CDLL(ctypes.util.find_library('curl'));library.curl_version.restype=ctypes.c_char_p
+client=library.curl_version().decode();assert client.startswith('libcurl/8.23.0 ')
+paths=sorted({line.split(None,5)[-1].strip()for line in Path('/proc/self/maps').read_text().splitlines()if'libcurl.so.'in line and len(line.split(None,5))==6})
+loader={k:os.environ[k]for k in('LD_PRELOAD','LD_LIBRARY_PATH')if os.environ.get(k)}
+assert paths and not loader
+print(json.dumps({'CLI':{'path':'/usr/bin/curl','sha256':sha('/usr/bin/curl'),'version':version},
+                  'loaded_libraries':[{'path':p,'sha256':sha(p)}for p in paths],
+                  'client_library_version':client,'loader_environment':loader},sort_keys=True))
```

**File**: `hack/release/console-security-probes/libmount_identity.py` (added, +27/-0)
```diff
@@ -0,0 +1,27 @@
+"""Benign library-only check; never invokes mount or a namespace program."""
+import ctypes
+import hashlib
+import json
+import os
+from pathlib import Path
+
+record = json.loads(Path('/usr/local/share/rainbond-util-linux/actual-code-provenance.json').read_text())
+library = ctypes.CDLL('libmount.so.1')
+version = ctypes.c_char_p()
+library.mnt_get_library_version.argtypes = [ctypes.POINTER(ctypes.c_char_p)]
+library.mnt_get_library_version(ctypes.byref(version))
+features = ctypes.POINTER(ctypes.c_char_p)()
+library.mnt_get_library_features.argtypes = [ctypes.POINTER(ctypes.POINTER(ctypes.c_char_p))]
+count = library.mnt_get_library_features(ctypes.byref(features))
+assert 0 <= count < 100
+actual = {'version': version.value.decode(), 'features': [features[i].decode() for i in range(count)]}
+assert actual == record['build']['libmount_after']
+paths = sorted({line.split(None, 5)[-1].strip() for line in Path('/proc/self/maps').read_text().splitlines()
+                if 'libmount.so.' in line and len(line.split(None, 5)) == 6})
+sha = lambda path: hashlib.sha256(Path(path).read_bytes()).hexdigest()
+assert paths and all(sha(path) == record['build']['artifacts']['libmount.so.1.1.0']['sha256'] for path in paths)
+loader = {name: os.environ[name] for name in ('LD_PRELOAD', 'LD_LIBRARY_PATH') if os.environ.get(name)}
+assert not loader
+print(json.dumps({'logical_library': 'libmount.so.1', 'actual_library': actual,
+                  'actual_loaded_library_paths': [{'path': p, 'sha256': sha(p)} for p in paths],
+                  'loader_environment': loader, 'mount_or_namespace_command_executed': False}, sort_keys=True))
```

---

### Incident Patch 3: `cfa64a45` (2026-12-08)
**Commit Message**: fix: surface build progress and log collection failures (#2794)

Signed-off-by: 张启航 <[REDACTED_EMAIL]>
Co-authored-by: 张启航 <[REDACTED_EMAIL]>

**File**: `builder/build/cnb/build.go` (modified, +7/-1)
```diff
@@ -5,6 +5,7 @@ import (
 	"fmt"
 	"os"
 	"path/filepath"
+	"time"
 
 	"github.com/goodrain/rainbond/builder/build"
 	jobc "github.com/goodrain/rainbond/builder/job"
@@ -89,14 +90,19 @@ func (b *Builder) Build(re *build.Request) (*build.Response, error) {
 		logrus.Warnf("inject mirror config failed: %v", err)
 	}
 
+	preparing := time.Now()
+	re.Logger.Info("Preparing source directory access", map[string]string{"step": "build-prepare"})
 	if err := b.setSourceDirPermissions(re); err != nil {
 		logrus.Warnf("set source dir permissions failed: %v", err)
+		re.Logger.Info(fmt.Sprintf("Warning: source directory access preparation encountered an error: %v", err), map[string]string{"step": "build-prepare"})
+	} else {
+		re.Logger.Info(fmt.Sprintf("Source directory access ready (elapsed %s)", time.Since(preparing).Round(time.Millisecond)), map[string]string{"step": "build-prepare"})
 	}
 
 	buildImageName := build.CreateImageName(re.ServiceID, re.DeployVersion)
 
 	if err := b.runCNBBuildJob(re, buildImageName); err != nil {
-		re.Logger.Error(util.Translation("CNB build failed"), map[string]string{"step": "build-code", "status": "failure"})
+		re.Logger.Error(fmt.Sprintf("%s: %v", util.Translation("CNB build failed"), err), map[string]string{"step": "build-code", "status": "failure"})
 		logrus.Error("CNB build job error:", err.Error())
 		return nil, err
 	}
```

**File**: `builder/build/cnb/job.go` (modified, +34/-5)
```diff
@@ -19,6 +19,20 @@ import (
 	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
 )
 
+// cnbStartupScript emits markers before work that can otherwise remain silent.
+// Keep the failing command's exit code and exec the lifecycle without a wrapper.
+const cnbStartupScript = `echo '[BUILD STAGE] Preparing source directory permissions'
+started=$(date +%s)
+chown -R cnb:cnb /workspace
+result=$?
+if [ "$result" -ne 0 ]; then
+  echo "[BUILD STAGE] Source directory permission preparation failed (exit code $result)" >&2
+  exit "$result"
+fi
+echo "[BUILD STAGE] Source directory permissions ready (elapsed $(($(date +%s)-started))s)"
+echo '[BUILD STAGE] Starting CNB lifecycle'
+exec "$@"`
+
 // runCNBBuildJob creates and runs the CNB build pod
 func (b *Builder) runCNBBuildJob(re *build.Request, buildImageName string) error {
 	name := fmt.Sprintf("%s-%s", re.ServiceID, re.DeployVersion)
@@ -74,7 +88,11 @@ func (b *Builder) runCNBBuildJob(re *build.Request, buildImageName string) error
 		RunAsGroup: &rootUser,
 	}
 
-	ctx, cancel := context.WithCancel(context.Background())
+	parent := re.Ctx
+	if parent == nil {
+		parent = context.Background()
+	}
+	ctx, cancel := context.WithCancel(parent)
 	defer cancel()
 
 	secret, err := b.createAuthSecret(re)
@@ -139,7 +157,7 @@ func (b *Builder) runCNBBuildJob(re *build.Request, buildImageName string) error
 		ImagePullPolicy: corev1.PullIfNotPresent,
 		Stdin:           true,
 		StdinOnce:       true,
-		Command:         []string{"sh", "-c", `chown -R cnb:cnb /workspace && exec "$@"`, "--"},
+		Command:         []string{"sh", "-c", cnbStartupScript, "--"},
 		Args:            append([]string{CNBLifecycleCreatorPath}, creatorArgs...),
 		Env:             b.buildEnvVars(re),
 		VolumeMounts:    mounts,
@@ -153,6 +171,7 @@ func (b *Builder) runCNBBuildJob(re *build.Request, buildImageName string) error
 
 	writer := newCNBPhaseWriter(re.Logger.GetWriter("builder", "info"), re.Logger)
 	defer writer.finish()
+	re.Logger.Info(fmt.Sprintf("CNB build image: %s; run image: %s", cnbBuilderImage, cnbRunImage), map[string]string{"step": "build-prepare"})
 	reChan := channels.NewRingChannel(10)
 
 	logrus.Debugf("create CNB job[name: %s; namespace: %s]", job.Name, job.Namespace)
@@ -165,9 +184,10 @@ func (b *Builder) runCNBBuildJob(re *build.Request, buildImageName string) error
 
 	re.Logger.Info(util.Translation("create CNB build job success"), map[string]string{"step": "build-exector"})
 
-	defer b.jobCtrl.DeleteJob(job.Name)
+	defer func() { cancel(); b.jobCtrl.DeleteJob(job.Name) }()
 
 	err = b.waitingComplete(re, reChan)
+	cancel()
 	writer.finish()
 	return err
 }
@@ -431,14 +451,23 @@ func (b *Builder) waitingComplete(re *build.Request, reChan *channels.RingChanne
 	logComplete := false
 	jobComplete := false
 	var err error
+	ctx := re.Ctx
+	if ctx == nil {
+		ctx = context.Background()
+	}
 
 	timeout := time.NewTimer(time.Minute * 60)
 	defer timeout.Stop()
 	for {
 		select {
+		case <-ctx.Done():
+			return ctx.Err()
 		case <-timeout.C:
-			return fmt.Errorf("cnb build timed out (exceeded 60 minutes)")
-		case jobStatus := <-reChan.Out():
+			return fmt.Errorf("cnb build timed out (exceeded 60 minutes): %w", context.DeadlineExceeded)
+		case jobStatus, open := <-reChan.Out():
+			if !open {
+				return fmt.Errorf("cnb build status channel closed before completion")
+			}
 			status, ok := jobStatus.(string)
 			if !ok {
 				logrus.Warnf("unexpected job status type: %T", jobStatus)
```

**File**: `builder/build/cnb/startup_test.go` (added, +78/-0)
```diff
@@ -0,0 +1,78 @@
+package cnb
+
+import (
+	"context"
+	"io"
+	"os"
+	"os/exec"
+	"path/filepath"
+	"strings"
+	"testing"
+
+	"github.com/eapache/channels"
+	"github.com/goodrain/rainbond/builder/build"
+	"github.com/goodrain/rainbond/builder/parser/code"
+	"github.com/goodrain/rainbond/event"
+	corev1 "k8s.io/api/core/v1"
+)
+
+// capability_id: rainbond.cnb.build-startup-observability
+func TestCNBStartupReportsPermissionPreparationAndPreservesExit(t *testing.T) {
+	for _, fail := range []bool{false, true} {
+		t.Run(map[bool]string{false: "success", true: "permission failure"}[fail], func(t *testing.T) {
+			dir := t.TempDir()
+			chown := "#!/bin/sh\nexit 0\n"
+			if fail {
+				chown = "#!/bin/sh\nexit 17\n"
+			}
+			if err := os.WriteFile(filepath.Join(dir, "chown"), []byte(chown), 0755); err != nil {
+				t.Fatal(err)
+			}
+			command := exec.Command("sh", "-c", cnbStartupScript, "--", "sh", "-c", "echo lifecycle-started")
+			command.Env = append(os.Environ(), "PATH="+dir+":"+os.Getenv("PATH"))
+			output, err := command.CombinedOutput()
+			if !strings.Contains(string(output), "Preparing source directory permissions") {
+				t.Fatalf("missing startup log: %s", output)
+			}
+			if fail {
+				if err == nil || command.ProcessState.ExitCode() != 17 || strings.Contains(string(output), "lifecycle-started") || !strings.Contains(string(output), "failed") {
+					t.Fatalf("permission failure was hidden: %s, %v", output, err)
+				}
+			} else if err != nil || !strings.Contains(string(output), "Starting CNB lifecycle") || !strings.Contains(string(output), "elapsed") || !strings.Contains(string(output), "lifecycle-started") {
+				t.Fatalf("missing stage transition: %s, %v", output, err)
+			}
+		})
+	}
+}
+
+// capability_id: rainbond.cnb.build-startup-observability
+func TestCNBWaitingRespectsCancellationAndClosedResults(t *testing.T) {
+	ctx, cancel := context.WithCancel(context.Background())
+	cancel()
+	result := channels.NewRingChannel(1)
+	defer result.Close()
+	if err := (&Builder{}).waitingComplete(&build.Request{Ctx: ctx, Logger: event.GetTestLogger()}, result); err != context.Canceled {
+		t.Fatalf("cancellation not propagated: %v", err)
+	}
+	closed := channels.NewRingChannel(1)
+	closed.Close()
+	if err := (&Builder{}).waitingComplete(&build.Request{Logger: event.GetTestLogger()}, closed); err == nil {
+		t.Fatal("closed result channel must not wait for the build timeout")
+	}
+}
+
+// capability_id: rainbond.cnb.build-startup-observability
+func TestCNBJobInheritsCancellation(t *testing.T) {
+	ctx, cancel := context.WithCancel(context.Background())
+	cancel()
+	ctrl := &mockJobCtrl{execJobFn: func(jobCtx context.Context, _ *corev1.Pod, _ io.Writer, _ *channels.RingChannel) error {
+		if jobCtx.Err() != context.Canceled {
+			t.Fatal("build pod context detached from the request")
+		}
+		return jobCtx.Err()
+	}}
+	err := newTestBuilder(ctrl).runCNBBuildJob(&build.Request{Ctx: ctx, ServiceID: "svc", DeployVersion: "v1", SourceDir: newNodeDir(t), Lang: code.Nodejs, BuildEnvs: map[string]string{}, Logger: event.GetTestLogger()}, "registry.example/app:v1")
+	if err == nil {
+		t.Fatal("canceled build must not continue")
+	}
+}
```

**File**: `builder/job/job.go` (modified, +201/-157)
```diff
@@ -19,7 +19,6 @@
 package job
 
 import (
-	"bufio"
 	"context"
 	"fmt"
 	"io"
@@ -55,6 +54,7 @@ type controller struct {
 	namespace          string
 	subJobStatus       sync.Map
 	jobContainerStatus sync.Map
+	jobLogs            sync.Map
 }
 
 var jobController *controller
@@ -70,56 +70,23 @@ func InitJobController(rbdNamespace string, stop chan struct{}, kubeClient kuber
 		AddFunc: func(obj interface{}) {
 			job, _ := obj.(*corev1.Pod)
 			logrus.Infof("[Watch] Build job pod %s created", job.Name)
+			jobController.publishPodState(job)
 		},
 		DeleteFunc: func(obj interface{}) {
-			job, _ := obj.(*corev1.Pod)
-			if val, exist := jobController.subJobStatus.Load(job.Name); exist {
-				ch := val.(*channels.RingChannel)
-				ch.In() <- "cancel"
+			job, ok := obj.(*corev1.Pod)
+			if !ok {
+				if tombstone, valid := obj.(cache.DeletedFinalStateUnknown); valid {
+					job, _ = tombstone.Obj.(*corev1.Pod)
+				}
 			}
-
+			if job == nil {
+				return
+			}
+			jobController.publishJobDeletion(job.Name)
 			logrus.Infof("[Watch] Build job pod %s deleted", job.Name)
 		},
 		UpdateFunc: func(old, cur interface{}) {
-			job, _ := cur.(*corev1.Pod)
-			if len(job.Status.ContainerStatuses) > 0 {
-				buildContainer := job.Status.ContainerStatuses[0]
-				terminated := buildContainer.State.Terminated
-				if terminated != nil && terminated.ExitCode == 0 {
-					if val, exist := jobController.subJobStatus.Load(job.Name); exist {
-						logrus.Infof("job %s container exit 0 and complete", job.Name)
-						ch := val.(*channels.RingChannel)
-						ch.In() <- "complete"
-					}
-				}
-				if terminated != nil && terminated.ExitCode > 0 {
-					if val, exist := jobController.subJobStatus.Load(job.Name); exist {
-						logrus.Infof("job[%s] container exit %d and failed", job.Name, terminated.ExitCode)
-						ch := val.(*channels.RingChannel)
-						ch.In() <- "failed"
-					}
-				}
-				waiting := buildContainer.State.Waiting
-				if waiting != nil && waiting.Reason == "CrashLoopBackOff" {
-					logrus.Infof("job %s container status is waiting and reason is CrashLoopBackOff", job.Name)
-					if val, exist := jobController.subJobStatus.Load(job.Name); exist {
-						ch := val.(*channels.RingChannel)
-						ch.In() <- "failed"
-					}
-				}
-				if buildContainer.State.Running != nil || terminated != nil || (waiting != nil && waiting.Reason == "CrashLoopBackOff") {
-					// job container is ready
-					if val, exist := jobController.jobContainerStatus.Load(job.Name); exist {
-						jobContainerCh := val.(chan struct{})
-						// no block channel write
-						select {
-						case jobContainerCh <- struct{}{}:
-						default:
-							// if channel is block, ignore it
-						}
-					}
-				}
-			}
+			jobController.publishPodState(cur.(*corev1.Pod))
 		},
 	}
 	infFactory := informers.NewSharedInformerFactoryWithOptions(
@@ -156,102 +123,157 @@ func (c *controller) GetServiceJobs(serviceID string) ([]*corev1.Pod, error) {
 }
 
 func (c *controller) ExecJob(ctx context.Context, job *corev1.Pod, logger io.Writer, result *channels.RingChannel) error {
-	// one job, one job container channel
+	existing, _ := c.GetJob(job.Name)
+	if existing == nil {
+		if err := applyBuildPodResources(job); err != nil {
+			return fmt.Errorf("configure build pod resources: %w", err)
+		}
+	}
+	output := newBuildLogWriter(logger, time.Now())
 	jobContainerCh := make(chan struct{}, 1)
-	if j, _ := c.GetJob(job.Name); j != nil {
-		c.jobContainerStatus.Store(job.Name, jobContainerCh)
-		go c.getLogger(ctx, job.Name, logger, result, jobContainerCh)
+	c.jobLogs.Store(job.Name, output)
+	c.jobContainerStatus.Store(job.Name, jobContainerCh)
+	if result != nil {
 		c.subJobStatus.Store(job.Name, result)
-		return nil
 	}
-	if err := applyBuildPodResources(job); err != nil {
-		return fmt.Errorf("configure build pod resources: %w", err)
+	if existing == nil {
+		created, err := c.KubeClient.CoreV1().Pods(c.namespace).Create(ctx, job, metav1.CreateOptions{})
+		if err != nil {
+			c.jobLogs.Delete(job.Name)
+			c.jobContainerStatus.Delete(job.Name)
+			c.subJobStatus.Delete(job.Name)
+			return err
+		}
+		existing = created
+		output.message("build container created; waiting for scheduling and image preparation")
 	}
-	c.jobContainerStatus.Store(job.Name, jobContainerCh)
-	_, err := c.KubeClient.CoreV1().Pods(c.namespace).Create(ctx, job, metav1.CreateOptions{})
-	if err != nil {
-		return err
+	go c.getLogger(ctx, job.Name, output, result, jobContainerCh)
+	if ctx.Err() == nil {
+		c.publishPodState(existing)
+		go c.monitorJob(ctx, job.Name, output)
 	}
+	return nil
+}
 
-	// 检查 Pod 是否成功创建并运行
-	go func() {
-		// 最多检查 30 次，每次间隔 2 秒
-		for i := 0; i < 30; i++ {
+// publishPodState is shared by informer add/update events and the bounded poll
+// fallback, so fast-starting and already-running containers cannot miss logging.
+func (c *controller) publishPodState(pod *corev1.Pod) {
+	value, ok := c.jobLogs.Load(pod.Name)
+	if !ok {
+		return
+	}
+	o
```

**File**: `builder/job/log_stream.go` (added, +120/-0)
```diff
@@ -0,0 +1,120 @@
+package job
+
+import (
+	"bufio"
+	"context"
+	"fmt"
+	"io"
+	"strings"
+	"time"
+
+	corev1 "k8s.io/api/core/v1"
+	k8sErrors "k8s.io/apimachinery/pkg/api/errors"
+	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
+)
+
+type buildLogOpener func(context.Context, *corev1.PodLogOptions) (io.ReadCloser, error)
+
+// followBuildLogs retries log collection, never the build itself. Timestamps and
+// occurrence counts reconcile only the replay boundary, preserving real repeats.
+func followBuildLogs(ctx context.Context, open buildLogOpener, finished func(context.Context) bool, writer io.Writer, notice func(string), wait func(context.Context, time.Duration) bool) error {
+	var last time.Time
+	counts := make(map[string]int)
+	var lastErr error
+	for attempt := 1; attempt <= 3; attempt++ {
+		if err := ctx.Err(); err != nil {
+			return err
+		}
+		opts := &corev1.PodLogOptions{Follow: true, Timestamps: true}
+		if !last.IsZero() {
+			since := metav1.NewTime(last)
+			opts.SinceTime = &since
+		}
+		budget := make(map[string]int, len(counts))
+		for line, count := range counts {
+			budget[line] = count
+		}
+		streamCtx, cancel := context.WithCancel(ctx)
+		opening := time.AfterFunc(15*time.Second, cancel)
+		reader, err := open(streamCtx, opts)
+		opening.Stop()
+		if err == nil {
+			if attempt > 1 {
+				notice("build log connection restored")
+			}
+			buffer := bufio.NewReader(reader)
+			for {
+				line, readErr := buffer.ReadString('\n')
+				if line != "" {
+					stamp, body, timestamped := strings.Cut(line, " ")
+					timestamp, parseErr := time.Parse(time.RFC3339Nano, stamp)
+					if !timestamped || parseErr != nil {
+						body = line
+					} else {
+						if timestamp.Before(last) {
+							if readErr != nil {
+								err = readErr
+								break
+							}
+							continue
+						}
+						if timestamp.Equal(last) && budget[body] > 0 {
+							budget[body]--
+							if readErr != nil {
+								err = readErr
+								break
+							}
+							continue
+						}
+						if timestamp.After(last) {
+							last = timestamp
+							counts = make(map[string]int)
+							budget = make(map[string]int)
+						}
+						counts[body]++
+					}
+					if !strings.HasSuffix(body, "\n") {
+						body += "\n"
+					}
+					if _, err = io.WriteString(writer, body); err != nil {
+						reader.Close()
+						cancel()
+						return fmt.Errorf("write build log: %w", err)
+					}
+				}
+				if readErr != nil {
+					err = readErr
+					break
+				}
+			}
+			reader.Close()
+		}
+		cancel()
+		if ctx.Err() != nil {
+			return ctx.Err()
+		}
+		if err == io.EOF && finished(ctx) {
+			return nil
+		}
+		lastErr = err
+		notice(fmt.Sprintf("build log connection interrupted (attempt %d/3): %v", attempt, err))
+		if k8sErrors.IsForbidden(err) || k8sErrors.IsUnauthorized(err) {
+			return err
+		}
+		if attempt < 3 && !wait(ctx, time.Duration(attempt)*time.Second) {
+			return ctx.Err()
+		}
+	}
+	return fmt.Errorf("build logs unavailable after 3 attempts: %w", lastErr)
+}
+
+func waitForLogRetry(ctx context.Context, delay time.Duration) bool {
+	timer := time.NewTimer(delay)
+	defer timer.Stop()
+	select {
+	case <-ctx.Done():
+		return false
+	case <-timer.C:
+		return true
+	}
+}
```

**File**: `builder/job/observability.go` (added, +165/-0)
```diff
@@ -0,0 +1,165 @@
+package job
+
+import (
+	"fmt"
+	"io"
+	"net/url"
+	"regexp"
+	"strings"
+	"sync"
+	"time"
+
+	corev1 "k8s.io/api/core/v1"
+)
+
+const buildSilenceInterval = time.Minute
+
+var diagnosticURL = regexp.MustCompile(`https?://[^\s"<>]+`)
+var diagnosticCredential = regexp.MustCompile(`(?i)(authorization\s*[:=]\s*(?:bearer\s+|basic\s+)?|(?:password|token|api[_-]?key|secret)\s*[:=]\s*)[^\s,;]+`)
+var logANSI = regexp.MustCompile(`\x1b\[[0-?]*[ -/]*[@-~]`)
+
+// buildLogWriter serializes build output and platform diagnostics. Platform
+// status messages never count as fresh output from the build process.
+type buildLogWriter struct {
+	mu           sync.Mutex
+	writer       io.Writer
+	lastOutput   time.Time
+	lastReminder time.Time
+	stage        string
+	stageStarted time.Time
+	podState     string
+	terminal     bool
+	terminalSent sync.Once
+	seenEvents   map[string]bool
+}
+
+func newBuildLogWriter(writer io.Writer, now time.Time) *buildLogWriter {
+	if writer == nil {
+		writer = io.Discard
+	}
+	return &buildLogWriter{writer: writer, lastOutput: now, stage: "waiting for build container", stageStarted: now, seenEvents: make(map[string]bool)}
+}
+
+func (w *buildLogWriter) Write(data []byte) (int, error) {
+	w.mu.Lock()
+	defer w.mu.Unlock()
+	n, err := w.writer.Write(data)
+	if n > 0 {
+		now := time.Now()
+		w.lastOutput = now
+		for _, line := range strings.Split(string(data[:n]), "\n") {
+			line = strings.TrimSpace(logANSI.ReplaceAllString(line, ""))
+			stage := ""
+			switch line {
+			case "[BUILD STAGE] Preparing source directory permissions":
+				stage = "preparing source directory permissions"
+			case "[BUILD STAGE] Starting CNB lifecycle":
+				stage = "starting CNB lifecycle; waiting for its first phase log"
+			case "===> ANALYZING", "===> DETECTING", "===> RESTORING", "===> BUILDING", "===> EXPORTING":
+				stage = strings.TrimPrefix(line, "===> ")
+			}
+			if stage != "" && stage != w.stage {
+				w.stage, w.stageStarted = stage, now
+			}
+		}
+	}
+	return n, err
+}
+
+func (w *buildLogWriter) message(message string) {
+	w.mu.Lock()
+	defer w.mu.Unlock()
+	w.messageLocked(message)
+}
+
+func (w *buildLogWriter) messageLocked(message string) {
+	if _, err := fmt.Fprintf(w.writer, "[BUILD STATUS] %s\n", sanitizeBuildDiagnostic(message)); err != nil {
+		// The caller still tracks the real build outcome when its log sink fails.
+		return
+	}
+}
+
+func (w *buildLogWriter) reportSilence(now time.Time) {
+	w.mu.Lock()
+	defer w.mu.Unlock()
+	if w.terminal || now.Sub(w.lastOutput) < buildSilenceInterval || (!w.lastReminder.IsZero() && now.Sub(w.lastReminder) < buildSilenceInterval) {
+		return
+	}
+	w.lastReminder = now
+	w.messageLocked(fmt.Sprintf("no new build output for %s; last confirmed stage: %s (elapsed %s); container state: %s. Build execution is still being monitored", now.Sub(w.lastOutput).Round(time.Second), w.stage, now.Sub(w.stageStarted).Round(time.Second), w.podState))
+}
+
+func (w *buildLogWriter) observePod(pod *corev1.Pod, now time.Time) {
+	w.mu.Lock()
+	defer w.mu.Unlock()
+	state := string(pod.Status.Phase)
+	if state == "" {
+		state = "Pending"
+	}
+	var details []string
+	if pod.Status.Reason != "" {
+		details = append(details, pod.Status.Reason)
+	}
+	for _, condition := range pod.Status.Conditions {
+		if condition.Type == corev1.PodScheduled && condition.Status == corev1.ConditionFalse {
+			details = append(details, condition.Reason+": "+condition.Message)
+		}
+	}
+	for _, container := range append(append([]corev1.ContainerStatus{}, pod.Status.InitContainerStatuses...), pod.Status.ContainerStatuses...) {
+		if waiting := container.State.Waiting; waiting != nil {
+			details = append(details, container.Name+": "+waiting.Reason+": "+waiting.Message)
+		}
+		if terminated := container.State.Terminated; terminated != nil {
+			details = append(details, fmt.Sprintf("%s: %s (exit code %d)", container.Name, terminated.Reason, terminated.ExitCode))
+		}
+	}
+	if len(details) > 0 {
+		state += "; " + strings.Join(details, "; ")
+	}
+	state = sanitizeBuildDiagnostic(state)
+	if state != w.podState {
+		w.podState = state
+		w.messageLocked("build container state: " + state)
+	}
+	if pod.Status.Phase == corev1.PodRunning && w.stage == "waiting for build container" {
+		w.stage, w.stageStarted = "container started; waiting for build process output", now
+	}
+	w.terminal = pod.Status.Phase == corev1.PodFailed || pod.Status.Phase == corev1.PodSucceeded
+}
+
+func (w *buildLogWriter) observeEvents(events []corev1.Event) {
+	w.mu.Lock()
+	defer w.mu.Unlock()
+	for _, e := range events {
+		if e.Type != corev1.EventTypeWarning && e.Reason != "Pulling" && e.Reason != "Pulled" && e.Reason != "Failed" {
+			continue
+		}
+		message := sanitizeBuildDiagnostic(e.Reason + ": " + e.Message)
+		if w.seenEvents[message] {
+			continue
+		}
+		// Events are bounded per build so repeated cluster errors cannot grow memory forever.
+		if len(w.seenEvents) >= 100 {
+			retu
```

**File**: `builder/job/observability_test.go` (added, +355/-0)
```diff
@@ -0,0 +1,355 @@
+package job
+
+import (
+	"bytes"
+	"context"
+	"errors"
+	"io"
+	"strings"
+	"sync"
+	"testing"
+	"time"
+
+	"github.com/eapache/channels"
+	corev1 "k8s.io/api/core/v1"
+	k8sErrors "k8s.io/apimachinery/pkg/api/errors"
+	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
+	"k8s.io/apimachinery/pkg/runtime"
+	"k8s.io/client-go/informers"
+	"k8s.io/client-go/kubernetes/fake"
+	k8stesting "k8s.io/client-go/testing"
+)
+
+// capability_id: rainbond.builder.build-observability
+func TestBuildObservationReportsSilenceWithoutFailingBuild(t *testing.T) {
+	var output bytes.Buffer
+	now := time.Unix(100, 0)
+	w := newBuildLogWriter(&output, now)
+	w.observePod(&corev1.Pod{Status: corev1.PodStatus{Phase: corev1.PodRunning}}, now)
+	w.Write([]byte("\x1b[36m===> RESTORING\x1b[0m\n"))
+	w.mu.Lock()
+	w.lastOutput = now
+	w.stageStarted = now
+	w.mu.Unlock()
+	w.reportSilence(now.Add(59 * time.Second))
+	if strings.Contains(output.String(), "no new build output") {
+		t.Fatal("silence warning was emitted before the threshold")
+	}
+	w.reportSilence(now.Add(time.Minute))
+	w.reportSilence(now.Add(61 * time.Second))
+	if strings.Count(output.String(), "no new build output") != 1 || !strings.Contains(output.String(), "RESTORING") || !strings.Contains(output.String(), "1m0s") {
+		t.Fatalf("missing or repeated silence warning: %s", output.String())
+	}
+	if strings.Contains(output.String(), "failed") {
+		t.Fatal("silence must not imply build failure")
+	}
+	w.reportSilence(now.Add(2 * time.Minute))
+	if strings.Count(output.String(), "no new build output") != 2 {
+		t.Fatal("status messages incorrectly reset the last build output time")
+	}
+	w.observePod(&corev1.Pod{Status: corev1.PodStatus{Phase: corev1.PodSucceeded}}, now.Add(2*time.Minute))
+	w.reportSilence(now.Add(3 * time.Minute))
+	if strings.Count(output.String(), "no new build output") != 2 {
+		t.Fatal("completed builds must not keep emitting silence warnings")
+	}
+}
+
+// capability_id: rainbond.builder.build-observability
+func TestBuildObservationPreservesFailureAndDeduplicatesEvents(t *testing.T) {
+	var output bytes.Buffer
+	w := newBuildLogWriter(&output, time.Now())
+	pod := &corev1.Pod{Status: corev1.PodStatus{Phase: corev1.PodPending, ContainerStatuses: []corev1.ContainerStatus{{Name: "build", State: corev1.ContainerState{Waiting: &corev1.ContainerStateWaiting{Reason: "ImagePullBackOff", Message: "Get https://registry.example/v2/: connection timed out"}}}}}}
+	w.observePod(pod, time.Now())
+	w.observePod(pod, time.Now())
+	if strings.Count(output.String(), "ImagePullBackOff") != 1 || !strings.Contains(output.String(), "registry.example") {
+		t.Fatalf("missing or duplicate waiting reason: %s", output.String())
+	}
+	e := corev1.Event{ObjectMeta: metav1.ObjectMeta{UID: "event"}, Reason: "Failed", Message: "registry connection timed out"}
+	w.observeEvents([]corev1.Event{e, e})
+	if strings.Count(output.String(), "registry connection timed out") != 1 {
+		t.Fatal("duplicate Kubernetes events must be suppressed")
+	}
+	pod.Status = corev1.PodStatus{Phase: corev1.PodFailed, ContainerStatuses: []corev1.ContainerStatus{{Name: "build", State: corev1.ContainerState{Terminated: &corev1.ContainerStateTerminated{Reason: "OOMKilled", ExitCode: 137}}}}}
+	w.observePod(pod, time.Now())
+	if !strings.Contains(output.String(), "OOMKilled") || !strings.Contains(output.String(), "137") {
+		t.Fatalf("missing container failure evidence: %s", output.String())
+	}
+}
+
+// capability_id: rainbond.builder.build-observability
+func TestBuildDiagnosticRemovesSensitiveURLParts(t *testing.T) {
+	message := sanitizeBuildDiagnostic("Get https://$REGISTRY_USER:$REGISTRY_PASSWORD@registry.example/v2/?token=$REGISTRY_TOKEN: timeout")
+	for _, placeholder := range []string{"$REGISTRY_USER", "$REGISTRY_PASSWORD", "$REGISTRY_TOKEN"} {
+		if strings.Contains(message, placeholder) {
+			t.Fatal("diagnostic exposed a sensitive URL component")
+		}
+	}
+	if !strings.Contains(message, "registry.example") || !strings.Contains(message, "timeout") {
+		t.Fatal("diagnostic removed the useful error context")
+	}
+	if len(sanitizeBuildDiagnostic(strings.Repeat("x", 10000))) > 2200 {
+		t.Fatal("diagnostics must be bounded")
+	}
+}
+
+// capability_id: rainbond.builder.build-observability
+func TestBuildObservationSerializesWrites(t *testing.T) {
+	var output bytes.Buffer
+	w := newBuildLogWriter(&output, time.Now())
+	var group sync.WaitGroup
+	for i := 0; i < 20; i++ {
+		group.Add(1)
+		go func() { defer group.Done(); w.Write([]byte("build output\n")); w.message("status update") }()
+	}
+	group.Wait()
+	if strings.Count(output.String(), "build output\n") != 20 || strings.Count(output.String(), "status update") != 20 {
+		t.Fatal("concurrent log messages were lost")
+	}
+}
+
+type interruptedLogReader struct{ read bool }
+
+func (r *interruptedLogReader) Read(p []byte) (int, error) {
+	if r.read {
+		return 0, io.ErrUnexpectedEOF
+	}
+	r.read = true
+	return copy(p, "2026-12-08T01:0
```

**File**: `test-manifest.json` (modified, +37/-0)
```diff
@@ -611,6 +611,25 @@
       "test_type": "regression",
       "status": "active"
     },
+    {
+      "id": "rainbond.builder.build-observability",
+      "title": "Build startup status, silence reminders and resilient log collection",
+      "title_zh": "Build startup status, silence reminders and resilient log collection",
+      "interface_type": "workflow",
+      "interface": "builder.job.ExecJob",
+      "code_paths": [
+        "builder/job/job.go",
+        "builder/job/observability.go",
+        "builder/job/log_stream.go"
+      ],
+      "tests": [
+        {
+          "path": "builder/job/observability_test.go"
+        }
+      ],
+      "test_type": "regression",
+      "status": "active"
+    },
     {
       "id": "rainbond.builder.build-pod-resources",
       "title": "Build pod CPU and memory from chaos environment",
@@ -4311,6 +4330,24 @@
       "test_type": "regression",
       "status": "active"
     },
+    {
+      "id": "rainbond.cnb.build-startup-observability",
+      "title": "CNB permission preparation logs and cancellation propagation",
+      "title_zh": "CNB permission preparation logs and cancellation propagation",
+      "interface_type": "workflow",
+      "interface": "builder.build.cnb.runCNBBuildJob",
+      "code_paths": [
+        "builder/build/cnb/job.go",
+        "builder/build/cnb/build.go"
+      ],
+      "tests": [
+        {
+          "path": "builder/build/cnb/startup_test.go"
+        }
+      ],
+      "test_type": "regression",
+      "status": "active"
+    },
     {
       "id": "rainbond.cnb.builder-image",
       "title": "Resolve CNB builder image from environment",
```

#### Recent Merged Pull Requests:
- **PR #2799** (2026-12-08): fix: publish delivery artifacts to the managed registry (@ZhangSetSail)
- **PR #2798** (2026-12-08): fix: retain Pod type metadata in resource center YAML (@ZhangSetSail)
- **PR #2797** (2026-12-09): fix: pin startup identity for stopped VM snapshots (@ZhangSetSail)
- **PR #2796** (2026-12-08): fix(cnb): verify legacy catalog when compiled defaults are used (@yangkaa)
- **PR #2795** (2026-12-08): fix: use Aliyun tags for the BuildKit and PHP build images (@yangkaa)
- **PR #2794** (2026-12-08): fix: surface build progress and log collection failures (@ZhangSetSail)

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

## X. cnb): verify legacy catalog when compiled defaults are used

**RULE**:
When implementing operations in `builder/build/cnb/automatic_default_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in goodrain/rainbond. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c2652402`: cnb): verify legacy catalog when compiled defaults are used. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `builder/build/cnb/automatic_default_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:

// A legacy release trusts only its compiled default images; an operator override
// of either image leaves the catalog unknown so automatic defaults stay blocked.
func TestLegacyReleaseVerifiesOnlyCompiledDefaultImages(t *testing.T) {
	if constants.CNBReleaseVersion != cnbruntime.LegacyRelease {
		t.Skip("generated release pins images by digest")
	}
	t.Setenv("CNB_BUILDER_IMAGE", "")
	t.Setenv("CNB_RUN_IMAGE", "")
	for key, value := range RuntimeCapabilities().Languages {
		if value.State != "verified" || value.Identity == "" {
			t.Fatalf("legacy %s with compiled defaults must be verified: %+v", key, value)
		}
	}
	for _, env := range []string{"CNB_BUILDER_IMAGE", "CNB_RUN_IMAGE"} {
		t.Run(env, func(t *testing.T) {
			t.Setenv(env, "custom.example/changed:mutable")
			for key, value := range RuntimeCapabilities().Languages {
				if value.State != "unknown" || value.Identity != "" {
					t.Fatalf("legacy %s with %s override must stay unknown: %+v", key, env, value)
				}
			}
		})
	}
}
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	if constants.CNBReleaseManifestSHA256 == "" || constants.CNBReleaseLockSHA256 == "" {
		for key, value := range capabilities.Languages {
			if value.State != "unknown" || value.Identity != "" {
				t.Fatalf("legacy %s was attested: %+v", key, value)
			}
		}
		return
	}
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c2652402` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
