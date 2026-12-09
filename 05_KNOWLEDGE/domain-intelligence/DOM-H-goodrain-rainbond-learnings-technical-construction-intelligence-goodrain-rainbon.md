# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: goodrain-rainbond-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "goodrain-rainbond-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T23:48:37.456Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-goodrain-rainbond-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [goodrain-rainbond-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T23:48:37.456Z`  
> **Learning ID**: `LEARN-EVO-goodrain-rainbond-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), C (Market & Business Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from goodrain-rainbond-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/goodrain-rainbond-learnings.md`  
> **Source**: github ([https://github.com/goodrain/rainbond](https://github.com/goodrain/rainbond))  
> **Source Version**: `d56e2a69`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-09T23:48:29.267Z  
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
> **Harvest Timestamp**: 2026-12-09T23:48:29.259Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `goodrain/rainbond`
- **Description**: Rainbond is an open-source container platform that requires no Kubernetes expertise. Its core capabilities are 100% open source.  It abstracts away infrastructure complexity and provides a unified way to deploy and manage business applications, AI-generated projects, open-source AI software, and large language model services. AI helps teams deploy 
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 6321 stars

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

### Incident Patch 1: `433f119c` (2026-12-09)
**Commit Message**: fix: verify online upgrade results and protect in-memory MQ

Preserve partial component/region failures, bind completion to target images and owned Pod evidence, and run configured-namespace coordination preflight before image changes. Wait for the current rollout generation and avoid attributing old Pod failures to a new target.

Block actual volatile MQ image replacement before any patch, keep unchanged MQ references without rolling the broker, and correct the prefixed read-only queue-size lookup. Document the official 6.12 drain-evidence limitation.

Validated with full Go build/vet, relevant package and MQ race tests, managed test inventory, independent review and successful complete PR CI.

Signed-off-by: 张启航 <[REDACTED_EMAIL]>

**File**: `api/controller/cluster.go` (modified, +152/-22)
```diff
@@ -21,37 +21,46 @@ package controller
 import (
 	"context"
 	"encoding/json"
+	"errors"
 	"fmt"
 	"io"
 	"net/http"
 	"os"
 	"path"
 	"path/filepath"
+	"sort"
 	"strconv"
 	"strings"
 
+	"github.com/distribution/reference"
 	"github.com/go-chi/chi"
 	"github.com/goodrain/rainbond-operator/api/v1alpha1"
 	"github.com/goodrain/rainbond-operator/util/constants"
 	"github.com/goodrain/rainbond/api/handler"
 	"github.com/goodrain/rainbond/api/model"
 	"github.com/goodrain/rainbond/builder/parser/code"
+	"github.com/goodrain/rainbond/config/configs"
 	"github.com/goodrain/rainbond/db"
 	dbmodel "github.com/goodrain/rainbond/db/model"
 	"github.com/goodrain/rainbond/pkg/component/k8s"
+	"github.com/goodrain/rainbond/pkg/upgradepreflight"
 	utils "github.com/goodrain/rainbond/util"
 	"github.com/goodrain/rainbond/util/cnbruntime"
 	releaseconstants "github.com/goodrain/rainbond/util/constants"
 	"github.com/jinzhu/gorm"
 	"github.com/sirupsen/logrus"
 	"k8s.io/apimachinery/pkg/types"
+	"k8s.io/apimachinery/pkg/util/validation"
 	k8sclient "sigs.k8s.io/controller-runtime/pkg/client"
 
 	httputil "github.com/goodrain/rainbond/util/http"
 )
 
 // ClusterController -
 type ClusterController struct {
+	upgradeClient        k8sclient.Client
+	upgradePreflight     func(context.Context, k8sclient.Client, string) error
+	upgradeStatusHandler handler.ClusterHandler
 }
 
 // GetClusterInfo -
@@ -433,39 +442,160 @@ func (c *ClusterController) ListRainbondComponents(w http.ResponseWriter, r *htt
 	httputil.ReturnSuccess(r, w, components)
 }
 
-// Upgrade 自动升级集群端的镜像
+// Upgrade changes the requested component images. Accepted does not mean rolled out.
 func (c *ClusterController) Upgrade(w http.ResponseWriter, r *http.Request) {
-	body := make(map[string]string)
-	err := json.NewDecoder(r.Body).Decode(&body)
-	if err != nil {
-		httputil.ReturnBcodeError(r, w, err)
+	var targets map[string]string
+	decoder := json.NewDecoder(http.MaxBytesReader(w, r.Body, 64*1024))
+	if err := decoder.Decode(&targets); err != nil {
+		httputil.ReturnError(r, w, http.StatusBadRequest, "invalid upgrade targets")
+		return
+	}
+	var extra interface{}
+	if err := decoder.Decode(&extra); err != io.EOF || validateUpgradeTargets(targets) != nil {
+		httputil.ReturnError(r, w, http.StatusBadRequest, "invalid upgrade targets")
+		return
+	}
+	cli := c.upgradeClient
+	if cli == nil {
+		cli = k8s.Default().K8sClient
+	}
+	namespace := utils.GetenvDefault("RBD_NAMESPACE", constants.Namespace)
+	if configuration := configs.Default(); configuration != nil && configuration.PublicConfig != nil && configuration.PublicConfig.RbdNamespace != "" {
+		namespace = configuration.PublicConfig.RbdNamespace
+	}
+	names := make([]string, 0, len(targets))
+	for name := range targets {
+		names = append(names, name)
+	}
+	sort.Strings(names)
+	result := model.UpgradeResult{Success: true, Components: make([]model.UpgradeComponentResult, 0, len(names))}
+	legacyErrors := make([]string, 0)
+	preflight := c.upgradePreflight
+	if preflight == nil {
+		preflight = upgradepreflight.CheckRegistryCoordination
+	}
+	// Inspect the current installation once before any requested image is changed.
+	if err := preflight(r.Context(), cli, namespace); err != nil {
+		message := "Upgrade preflight failed; verify the platform registry coordination configuration before retrying"
+		var coordinationError *upgradepreflight.RegistryCoordinationError
+		if errors.As(err, &coordinationError) {
+			message = coordinationError.Message
+			result.PreflightCode = coordinationError.Code
+		}
+		result.Success = false
+		for _, name := range names {
+			result.Components = append(result.Components, model.UpgradeComponentResult{Name: name, TargetImage: targets[name], Status: "Failed", Message: message})
+			legacyErrors = append(legacyErrors, fmt.Sprintf("%s: %s", name, message))
+		}
+		httputil.Return(r, w, http.StatusConflict, httputil.ResponseBody{Bean: result, List: legacyErrors})
 		return
 	}
-	res := make([]string, 0)
-	for k, v := range body {
-		var cpt v1alpha1.RbdComponent
-		err := k8s.Default().K8sClient.Get(context.Background(),
-			types.NamespacedName{Namespace: utils.GetenvDefault("RBD_NAMESPACE", constants.Namespace), Name: k}, &cpt)
-		if err != nil {
-			res = append(res, fmt.Sprintf(`%s获取异常%s`, k, err.Error()))
+
+	// The broker holds queued work in memory. A paused consumer or a legacy zero
+	// metric cannot prove that replacing it is safe. Never roll MQ from this API.
+	var retainedMQ *v1alpha1.RbdComponent
+	if image, requested := targets[handler.ComponentRBDMQ]; requested {
+		var current v1alpha1.RbdComponent
+		if err := cli.Get(r.Context(), types.NamespacedName{Namespace: namespace, Name: handler.ComponentRBDMQ}, &current); err != nil {
+			refuseUpgradeTargets(w, r, names, targets, http.StatusBadGateway, "MQ_INSPECTION_FAILED", "Cannot inspect the current MQ image; no component images were changed")
+			return
+		}
+		if !sameUpgradeImageReference(current.Spec.Image, ima
```

**File**: `api/controller/cluster_upgrade_results_test.go` (added, +317/-0)
```diff
@@ -0,0 +1,317 @@
+package controller
+
+import (
+	"context"
+	"encoding/json"
+	"fmt"
+	"net/http"
+	"net/http/httptest"
+	"net/url"
+	"strings"
+	"testing"
+
+	"github.com/goodrain/rainbond/api/handler"
+	"github.com/goodrain/rainbond/api/model"
+	"github.com/goodrain/rainbond/config/configs"
+	"github.com/spf13/pflag"
+
+	operator "github.com/goodrain/rainbond-operator/api/v1alpha1"
+	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
+	"k8s.io/apimachinery/pkg/runtime"
+	"k8s.io/apimachinery/pkg/types"
+	"sigs.k8s.io/controller-runtime/pkg/client"
+	"sigs.k8s.io/controller-runtime/pkg/client/fake"
+)
+
+type upgradeFailureClient struct {
+	client.Client
+	getFailure, patchFailure string
+	patches                  int
+	gets                     int
+}
+
+func (c *upgradeFailureClient) Get(ctx context.Context, key types.NamespacedName, obj client.Object, opts ...client.GetOption) error {
+	c.gets++
+	if key.Name == c.getFailure {
+		return fmt.Errorf("get denied")
+	}
+	return c.Client.Get(ctx, key, obj, opts...)
+}
+func (c *upgradeFailureClient) Patch(ctx context.Context, obj client.Object, patch client.Patch, opts ...client.PatchOption) error {
+	c.patches++
+	if obj.GetName() == c.patchFailure {
+		return fmt.Errorf("patch denied")
+	}
+	return c.Client.Patch(ctx, obj, patch, opts...)
+}
+func upgradeHTTPClient(t *testing.T) *upgradeFailureClient {
+	t.Helper()
+	scheme := runtime.NewScheme()
+	if err := operator.AddToScheme(scheme); err != nil {
+		t.Fatal(err)
+	}
+	objects := []client.Object{}
+	for _, name := range []string{"rbd-api", "rbd-worker"} {
+		objects = append(objects, &operator.RbdComponent{ObjectMeta: metav1.ObjectMeta{Name: name, Namespace: "rbd-system", Annotations: map[string]string{"preserve": "yes"}}, Spec: operator.RbdComponentSpec{Image: "example.com/rbd/old:v1"}})
+	}
+	return &upgradeFailureClient{Client: fake.NewClientBuilder().WithScheme(scheme).WithObjects(objects...).Build()}
+}
+
+// capability_id: rainbond.upgrade.http-component-results
+func TestUpgradeHTTPComponentResults(t *testing.T) {
+	for _, failure := range []string{"", "get", "patch"} {
+		t.Run(failure, func(t *testing.T) {
+			t.Setenv("RBD_NAMESPACE", "rbd-system")
+			cli := upgradeHTTPClient(t)
+			if failure == "get" {
+				cli.getFailure = "rbd-worker"
+			}
+			if failure == "patch" {
+				cli.patchFailure = "rbd-worker"
+			}
+			controller := &ClusterController{upgradeClient: cli, upgradePreflight: allowUpgradeTestPreflight}
+			w := httptest.NewRecorder()
+			controller.Upgrade(w, httptest.NewRequest(http.MethodPost, "/v2/cluster/rbd-upgrade", strings.NewReader(`{"rbd-worker":"example.com/rbd/worker:v2","rbd-api":"example.com/rbd/api:v2"}`)))
+			var body struct {
+				List []string `json:"list"`
+				Bean struct {
+					Success    bool `json:"success"`
+					Components []struct {
+						Name, Status, Message string
+						TargetImage           string `json:"target_image"`
+					} `json:"components"`
+				} `json:"bean"`
+			}
+			if err := json.Unmarshal(w.Body.Bytes(), &body); err != nil {
+				t.Fatal(err)
+			}
+			wantCode := http.StatusOK
+			if failure != "" {
+				wantCode = http.StatusBadGateway
+			}
+			if w.Code != wantCode || body.Bean.Success != (failure == "") || len(body.Bean.Components) != 2 {
+				t.Fatalf("unexpected upgrade result: HTTP %d %s", w.Code, w.Body.String())
+			}
+			if body.Bean.Components[0].Name != "rbd-api" || body.Bean.Components[0].Status != "Accepted" || body.Bean.Components[0].TargetImage != "example.com/rbd/api:v2" {
+				t.Fatalf("missing accepted target: %s", w.Body.String())
+			}
+			if failure != "" && (len(body.List) != 1 || body.Bean.Components[1].Status != "Failed" || body.Bean.Components[1].Message == "") {
+				t.Fatalf("partial failure hidden: %s", w.Body.String())
+			}
+			var updated operator.RbdComponent
+			if err := cli.Client.Get(context.Background(), types.NamespacedName{Namespace: "rbd-system", Name: "rbd-api"}, &updated); err != nil {
+				t.Fatal(err)
+			}
+			if updated.Spec.Image != "example.com/rbd/api:v2" || updated.Annotations["preserve"] != "yes" {
+				t.Fatal("valid component was not safely patched")
+			}
+		})
+	}
+}
+
+// capability_id: rainbond.upgrade.http-invalid-targets
+func TestUpgradeHTTPRejectsInvalidTargetsBeforeMutation(t *testing.T) {
+	for _, body := range []string{`{}`, `null`, `[]`, `{"rbd-api":""}`, `{"../bad":"example.com/rbd/api:v2"}`, `{"rbd-api":"https://example.com/api:v2"}`, `{"rbd-api":"example.com/api:v2"} {}`, `{"rbd-api":"example.com/api:v2","rbd-worker":1}`} {
+		t.Run(body, func(t *testing.T) {
+			cli := upgradeHTTPClient(t)
+			w := httptest.NewRecorder()
+			(&ClusterController{upgradeClient: cli, upgradePreflight: allowUpgradeTestPreflight}).Upgrade(w, httptest.NewRequest(http.MethodPost, "/", strings.NewReader(body)))
+			if w.Code != http.StatusBadRequest || cli.patches != 0 {
+				t.Fatalf("invalid input mutated resources: HTTP %d patches %d", w.Code, cli.patches)
+			}
+		})
+	}
+}
+
+type upgrade
```

**File**: `api/controller/cluster_upgrade_test.go` (modified, +16/-7)
```diff
@@ -11,6 +11,7 @@ import (
 
 	jsonpatch "github.com/evanphx/json-patch/v5"
 	"github.com/goodrain/rainbond-operator/api/v1alpha1"
+	"github.com/goodrain/rainbond/config/configs"
 	"github.com/goodrain/rainbond/pkg/component/k8s"
 	httputil "github.com/goodrain/rainbond/util/http"
 	"k8s.io/apimachinery/pkg/api/meta"
@@ -130,8 +131,8 @@ func TestUpgradeReportsComponentErrorsAndContinues(t *testing.T) {
 		failMethod string
 		message    string
 	}{
-		{name: "get failure", failMethod: http.MethodGet, message: "rbd-failed获取异常"},
-		{name: "patch failure", failMethod: http.MethodPatch, message: "rbd-failed更新异常"},
+		{name: "get failure", failMethod: http.MethodGet, message: "rbd-failed: access denied"},
+		{name: "patch failure", failMethod: http.MethodPatch, message: "rbd-failed: access denied"},
 	} {
 		t.Run(tc.name, func(t *testing.T) {
 			t.Setenv("RBD_NAMESPACE", "rbd-system")
@@ -154,7 +155,7 @@ func TestUpgradeReportsComponentErrorsAndContinues(t *testing.T) {
 				_, _ = io.WriteString(w, `{"apiVersion":"rainbond.io/v1alpha1","kind":"RbdComponent","metadata":{"name":"`+name+`","namespace":"rbd-system"},"spec":{"image":"example.invalid/rainbond:old"}}`)
 			})
 
-			response := runUpgradeRequest(t, `{"rbd-failed":"example.invalid/rainbond:new","rbd-success":"example.invalid/rainbond:new"}`)
+			response := runUpgradeRequest(t, `{"rbd-failed":"example.invalid/rainbond:new","rbd-success":"example.invalid/rainbond:new"}`, http.StatusBadGateway)
 			failures, ok := response.List.([]interface{})
 			if !ok || len(failures) != 1 {
 				t.Fatalf("expected one component error, got %v", response.List)
@@ -169,13 +170,21 @@ func TestUpgradeReportsComponentErrorsAndContinues(t *testing.T) {
 	}
 }
 
-func runUpgradeRequest(t *testing.T, body string) httputil.ResponseBody {
+func runUpgradeRequest(t *testing.T, body string, expectedStatus ...int) httputil.ResponseBody {
 	t.Helper()
+	configuration := configs.Default()
+	previousNamespace := configuration.PublicConfig.RbdNamespace
+	t.Cleanup(func() { configuration.PublicConfig.RbdNamespace = previousNamespace })
+	configuration.PublicConfig.RbdNamespace = "" // Fixture exercises the existing env/default fallback.
 	req := httptest.NewRequest(http.MethodPost, "/v2/cluster/rbd-upgrade", strings.NewReader(body))
 	recorder := httptest.NewRecorder()
-	(&ClusterController{}).Upgrade(recorder, req)
-	if recorder.Code != http.StatusOK {
-		t.Fatalf("expected status 200, got %d: %s", recorder.Code, recorder.Body.String())
+	(&ClusterController{upgradePreflight: allowUpgradeTestPreflight}).Upgrade(recorder, req)
+	wantStatus := http.StatusOK
+	if len(expectedStatus) > 0 {
+		wantStatus = expectedStatus[0]
+	}
+	if recorder.Code != wantStatus {
+		t.Fatalf("expected status %d, got %d: %s", wantStatus, recorder.Code, recorder.Body.String())
 	}
 	var response httputil.ResponseBody
 	if err := json.Unmarshal(recorder.Body.Bytes(), &response); err != nil {
```

**File**: `api/handler/cluster.go` (modified, +1/-251)
```diff
@@ -40,7 +40,6 @@ import (
 	"github.com/pkg/errors"
 	"github.com/shirou/gopsutil/v4/disk"
 	"github.com/sirupsen/logrus"
-	appsv1 "k8s.io/api/apps/v1"
 	corev1 "k8s.io/api/core/v1"
 	apierrors "k8s.io/apimachinery/pkg/api/errors"
 	"k8s.io/apimachinery/pkg/api/meta"
@@ -54,7 +53,6 @@ import (
 	"k8s.io/client-go/dynamic"
 	"k8s.io/client-go/kubernetes"
 	"k8s.io/client-go/rest"
-	"k8s.io/client-go/util/retry"
 	"sigs.k8s.io/controller-runtime/pkg/client"
 	gateway "sigs.k8s.io/gateway-api/pkg/client/clientset/versioned/typed/apis/v1beta1"
 )
@@ -107,7 +105,7 @@ type ClusterHandler interface {
 	UpdateAbility(abilityID string, ability *unstructured.Unstructured) error
 	GenerateAbilityID(ability *unstructured.Unstructured) string
 	ListRainbondComponents(ctx context.Context) (res []*model.RainbondComponent, err error)
-	ListUpgradeStatus() ([]model.ComponentStatus, error)
+	ListUpgradeStatus(targets ...map[string]string) ([]model.ComponentStatus, error)
 	GetClusterRegionStatus() (map[string]interface{}, error)
 	CheckReadiness(ctx context.Context) (*model.RegionReadiness, error)
 	BootstrapAgentKubeconfig(ctx context.Context, req *AgentKubeconfigBootstrapRequest) (*AgentKubeconfigBootstrapResponse, error)
@@ -1092,254 +1090,6 @@ const (
 	ComponentRBDMQ            = "rbd-mq"            // deployment
 )
 
-func (c *clusterAction) ListUpgradeStatus() ([]model.ComponentStatus, error) {
-	components := []string{ComponentRainbondOperator, ComponentRBDAPI, ComponentRBDWorker, ComponentRBDAPPUI, ComponentRBDChaos, ComponentRBDMQ}
-	var statuses []model.ComponentStatus
-
-	// 遍历所有组件并查询其状态
-	for _, component := range components {
-		var status model.ComponentStatus
-		status.Name = component
-
-		// 根据组件类型查询状态
-		if component == ComponentRBDChaos {
-			// DaemonSet 状态检查，包含重试机制
-			dsStatus, err := retryStatusCheck(func() (model.ComponentStatus, error) {
-				return c.checkDaemonSetStatus(component)
-			})
-			if err != nil {
-				status.Status = "Failed"
-				status.Message = err.Error()
-			} else {
-				status = dsStatus
-			}
-		} else {
-			// 检查组件是否存在，ComponentRBDAPPUI 是可选的
-			exists, err := c.checkComponentExists(component)
-			if err != nil {
-				// 处理组件存在性检查中的错误
-				status.Status = "Failed"
-				status.Message = fmt.Sprintf("error checking component existence: %v", err)
-				statuses = append(statuses, status)
-				continue
-			}
-			if !exists {
-				// 如果组件不存在则跳过
-				continue
-			}
-			// Deployment 状态检查，包含重试机制
-			deployStatus, err := retryStatusCheck(func() (model.ComponentStatus, error) {
-				return c.checkDeploymentStatus(component)
-			})
-			if err != nil {
-				status.Status = "Failed"
-				status.Message = err.Error()
-			} else {
-				status = deployStatus
-			}
-		}
-		statuses = append(statuses, status)
-	}
-	return statuses, nil
-}
-
-// 重试机制封装，防止短暂的错误导致失败
-func retryStatusCheck(checkFunc func() (model.ComponentStatus, error)) (model.ComponentStatus, error) {
-	var status model.ComponentStatus
-	var err error
-	retryErr := retry.OnError(retry.DefaultRetry, func(err error) bool {
-		// Retry on any error
-		return true
-	}, func() error {
-		status, err = checkFunc()
-		return err
-	})
-	if retryErr != nil {
-		return model.ComponentStatus{}, retryErr
-	}
-	return status, nil
-}
-
-// 检查组件是否存在（用于处理可选的组件，如 ComponentRBDAPPUI）
-func (c *clusterAction) checkComponentExists(componentName string) (bool, error) {
-	// 检查 Deployment 是否存在
-	_, err := c.clientset.AppsV1().Deployments(c.namespace).Get(context.TODO(), componentName, metav1.GetOptions{})
-	if err == nil {
-		return true, nil
-	} else if apierrors.IsNotFound(err) {
-		// 如果返回 404 错误，说明该组件不存在
-		return false, nil
-	} else {
-		// 其他类型的错误
-		return false, fmt.Errorf("error checking component %s existence: %v", componentName, err)
-	}
-}
-
-func (c *clusterAction) checkDeploymentStatus(deploymentName string) (model.ComponentStatus, error) {
-	deployment, err := c.clientset.AppsV1().Deployments(c.namespace).Get(context.TODO(), deploymentName, metav1.GetOptions{})
-	if err != nil {
-		return model.ComponentStatus{}, fmt.Errorf("error getting deployment %s: %v", deploymentName, err)
-	}
-
-	replicas := *deployment.Spec.Replicas                        // 总期望副本数
-	updatedReplicas := deployment.Status.UpdatedReplicas         // 更新到新镜像的副本数
-	availableReplicas := deployment.Status.AvailableReplicas     // 可用副本数
-	unavailableReplicas := deployment.Status.UnavailableReplicas // 不可用副本数
-
-	status := model.ComponentStatus{
-		Name: deploymentName,
-	}
-
-	// 检查升级是否还在进行
-	isProgressing := false
-	for _, condition := range deployment.Status.Conditions {
-		if condition.Type == appsv1.DeploymentProgressing && condition.Status == corev1.ConditionTrue {
-			isProgressing = true
-			break
-		}
-	}
-
-	// 如果 replicas 与 updatedReplicas 相等，且 unavailableReplicas 为 0，说明升级完成
-	if updatedReplicas == replicas && unavailableReplicas == 0 {
-		status.Status = "Completed"
-		status.Progress = 100
-	} else {
-		status.Status = "Upgrading"
-		// 更新进度：结合 updatedReplicas
```

**File**: `api/handler/cluster_upgrade_status.go` (added, +354/-0)
```diff
@@ -0,0 +1,354 @@
+package handler
+
+import (
+	"context"
+	"fmt"
+	"sort"
+	"strings"
+
+	"github.com/distribution/reference"
+	operator "github.com/goodrain/rainbond-operator/api/v1alpha1"
+	"github.com/goodrain/rainbond/api/model"
+	appsv1 "k8s.io/api/apps/v1"
+	corev1 "k8s.io/api/core/v1"
+	apierrors "k8s.io/apimachinery/pkg/api/errors"
+	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
+	"k8s.io/apimachinery/pkg/types"
+)
+
+// ListUpgradeStatus accepts the original target images so a failed CR patch can
+// never be mistaken for a completed rollout of the previously installed image.
+// Calls without targets retain the legacy inventory and verify current CR images.
+func (c *clusterAction) ListUpgradeStatus(targets ...map[string]string) ([]model.ComponentStatus, error) {
+	components := []string{ComponentRainbondOperator, ComponentRBDAPI, ComponentRBDWorker, ComponentRBDAPPUI, ComponentRBDChaos, ComponentRBDMQ}
+	requested := map[string]string{}
+	if len(targets) > 0 && len(targets[0]) > 0 {
+		requested = targets[0]
+		components = make([]string, 0, len(requested))
+		for name := range requested {
+			components = append(components, name)
+		}
+		sort.Strings(components)
+	}
+	statuses := make([]model.ComponentStatus, 0, len(components))
+	for _, name := range components {
+		var status model.ComponentStatus
+		var err error
+		if name == ComponentRBDChaos {
+			status, err = c.checkDaemonSetStatus(name, requested[name])
+		} else {
+			status, err = c.checkDeploymentStatus(name, requested[name])
+		}
+		if err != nil {
+			if name == ComponentRBDAPPUI && requested[name] == "" && apierrors.IsNotFound(err) {
+				continue
+			}
+			status.Name = name
+			if status.TargetImage == "" {
+				status.TargetImage = requested[name]
+			}
+			status.Status = "Failed"
+			status.Message = err.Error()
+			if status.PodImages == nil {
+				status.PodImages = []model.UpgradePodImage{}
+			}
+		}
+		statuses = append(statuses, status)
+	}
+	return statuses, nil
+}
+
+func (c *clusterAction) upgradeDesiredImage(name, requested, template string) (string, bool, error) {
+	if name == ComponentRainbondOperator {
+		if requested != "" {
+			return requested, true, nil
+		}
+		return template, true, nil
+	}
+	if c.client == nil {
+		return requested, false, fmt.Errorf("cannot read component %s desired image", name)
+	}
+	var component operator.RbdComponent
+	if err := c.client.Get(context.Background(), types.NamespacedName{Namespace: c.namespace, Name: name}, &component); err != nil {
+		return requested, false, fmt.Errorf("read component %s desired image: %w", name, err)
+	}
+	if requested != "" {
+		return requested, upgradeImagesMatch(component.Spec.Image, requested), nil
+	}
+	if component.Spec.Image == "" {
+		return "", false, fmt.Errorf("component %s has no desired image", name)
+	}
+	return component.Spec.Image, true, nil
+}
+
+func upgradeImagesMatch(actual, target string) bool {
+	if actual == "" || target == "" {
+		return false
+	}
+	actualRef, actualErr := reference.ParseNormalizedNamed(actual)
+	targetRef, targetErr := reference.ParseNormalizedNamed(target)
+	if actualErr != nil || targetErr != nil {
+		return false
+	}
+	actualDigest, actualHasDigest := actualRef.(reference.Digested)
+	targetDigest, targetHasDigest := targetRef.(reference.Digested)
+	if actualHasDigest && targetHasDigest {
+		return actualRef.Name() == targetRef.Name() && actualDigest.Digest() == targetDigest.Digest()
+	}
+	return reference.TagNameOnly(actualRef).String() == reference.TagNameOnly(targetRef).String()
+}
+
+func upgradeContainer(containers []corev1.Container, component string) (corev1.Container, bool) {
+	for _, container := range containers {
+		if container.Name == component {
+			return container, true
+		}
+	}
+	// Older operator installations may use a different container name. A single
+	// container is unambiguous; never pick a sidecar from a multi-container Pod.
+	if len(containers) == 1 {
+		return containers[0], true
+	}
+	return corev1.Container{}, false
+}
+
+func upgradeProgress(updated, available, desired int32) int64 {
+	if desired <= 0 {
+		return 0
+	}
+	progress := (int64(updated) + int64(available)) * 50 / int64(desired)
+	if progress > 99 {
+		return 99
+	}
+	if progress < 0 {
+		return 0
+	}
+	return progress
+}
+
+func (c *clusterAction) checkDeploymentStatus(name string, requested ...string) (model.ComponentStatus, error) {
+	deployment, err := c.clientset.AppsV1().Deployments(c.namespace).Get(context.Background(), name, metav1.GetOptions{})
+	if err != nil {
+		return model.ComponentStatus{}, fmt.Errorf("get deployment %s: %w", name, err)
+	}
+	container, found := upgradeContainer(deployment.Spec.Template.Spec.Containers, name)
+	target := ""
+	if len(requested) > 0 {
+		target = requested[0]
+	}
+	target, desiredMatches, err := c.upgradeDesiredImage(name, target, container.Image)
+	if err != nil {
+		return model.ComponentStatus{}, err
+	}
+	status := model.ComponentStatus{Name: name, TargetImage: targ
```

**File**: `api/handler/cluster_upgrade_status_test.go` (added, +385/-0)
```diff
@@ -0,0 +1,385 @@
+package handler
+
+import (
+	"context"
+	"encoding/json"
+	"net/http"
+	"net/http/httptest"
+	"testing"
+
+	operator "github.com/goodrain/rainbond-operator/api/v1alpha1"
+	"github.com/stretchr/testify/require"
+	appsv1 "k8s.io/api/apps/v1"
+	corev1 "k8s.io/api/core/v1"
+	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
+	"k8s.io/apimachinery/pkg/runtime"
+	"k8s.io/apimachinery/pkg/types"
+	"k8s.io/client-go/kubernetes"
+	"k8s.io/client-go/rest"
+	runtimefake "sigs.k8s.io/controller-runtime/pkg/client/fake"
+)
+
+const upgradeTarget = "registry.local/rbd-api:v6.13.0"
+
+func upgradeOwner(kind, name, uid string) metav1.OwnerReference {
+	controller := true
+	return metav1.OwnerReference{APIVersion: "apps/v1", Kind: kind, Name: name, UID: types.UID(uid), Controller: &controller}
+}
+
+type upgradeStatusFixture struct {
+	action     *clusterAction
+	deployment *appsv1.Deployment
+	replicaSet *appsv1.ReplicaSet
+	pods       []*corev1.Pod
+	component  *operator.RbdComponent
+	failPath   string
+	daemonSet  *appsv1.DaemonSet
+}
+
+func newUpgradeStatusFixture() *upgradeStatusFixture {
+	replicas := int32(1)
+	deployment := &appsv1.Deployment{
+		ObjectMeta: metav1.ObjectMeta{Name: ComponentRBDAPI, Namespace: "rbd-system", UID: "deployment", Generation: 2},
+		Spec:       appsv1.DeploymentSpec{Replicas: &replicas, Selector: &metav1.LabelSelector{MatchLabels: map[string]string{"component": ComponentRBDAPI}}, Template: corev1.PodTemplateSpec{Spec: corev1.PodSpec{Containers: []corev1.Container{{Name: ComponentRBDAPI, Image: upgradeTarget}}}}},
+		Status:     appsv1.DeploymentStatus{ObservedGeneration: 2, Replicas: 1, UpdatedReplicas: 1, ReadyReplicas: 1, AvailableReplicas: 1},
+	}
+	rs := &appsv1.ReplicaSet{ObjectMeta: metav1.ObjectMeta{Name: "api-new", Namespace: "rbd-system", UID: "replicaset", OwnerReferences: []metav1.OwnerReference{upgradeOwner("Deployment", ComponentRBDAPI, "deployment")}}}
+	pod := &corev1.Pod{
+		ObjectMeta: metav1.ObjectMeta{Name: "api-new-pod", Namespace: "rbd-system", UID: "pod", Labels: map[string]string{"component": ComponentRBDAPI}, OwnerReferences: []metav1.OwnerReference{upgradeOwner("ReplicaSet", rs.Name, string(rs.UID))}},
+		Spec:       corev1.PodSpec{Containers: []corev1.Container{{Name: ComponentRBDAPI, Image: upgradeTarget}}},
+		Status:     corev1.PodStatus{Phase: corev1.PodRunning, Conditions: []corev1.PodCondition{{Type: corev1.PodReady, Status: corev1.ConditionTrue}}, ContainerStatuses: []corev1.ContainerStatus{{Name: ComponentRBDAPI, Image: upgradeTarget, ImageID: "containerd://sha256:resolved", Ready: true, State: corev1.ContainerState{Running: &corev1.ContainerStateRunning{}}}}},
+	}
+	return &upgradeStatusFixture{deployment: deployment, replicaSet: rs, pods: []*corev1.Pod{pod}, component: &operator.RbdComponent{ObjectMeta: metav1.ObjectMeta{Name: ComponentRBDAPI, Namespace: "rbd-system"}, Spec: operator.RbdComponentSpec{Image: upgradeTarget}}}
+}
+
+func (f *upgradeStatusFixture) build(t *testing.T) *clusterAction {
+	t.Helper()
+	scheme := runtime.NewScheme()
+	require.NoError(t, operator.AddToScheme(scheme))
+	server := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
+		w.Header().Set("Content-Type", "application/json")
+		if f.failPath != "" && r.URL.Path == f.failPath {
+			w.WriteHeader(http.StatusForbidden)
+			_ = json.NewEncoder(w).Encode(metav1.Status{TypeMeta: metav1.TypeMeta{Kind: "Status", APIVersion: "v1"}, Status: "Failure", Message: "forbidden", Reason: metav1.StatusReasonForbidden, Code: 403})
+			return
+		}
+		var result interface{}
+		switch r.URL.Path {
+		case "/apis/apps/v1/namespaces/rbd-system/deployments/" + ComponentRBDAPI:
+			result = f.deployment
+		case "/apis/apps/v1/namespaces/rbd-system/replicasets/" + f.replicaSet.Name:
+			result = f.replicaSet
+		case "/apis/apps/v1/namespaces/rbd-system/daemonsets/" + ComponentRBDChaos:
+			result = f.daemonSet
+		case "/api/v1/namespaces/rbd-system/pods":
+			pods := corev1.PodList{Items: []corev1.Pod{}}
+			for _, pod := range f.pods {
+				pods.Items = append(pods.Items, *pod)
+			}
+			result = pods
+		default:
+			w.WriteHeader(http.StatusNotFound)
+			_ = json.NewEncoder(w).Encode(metav1.Status{TypeMeta: metav1.TypeMeta{Kind: "Status", APIVersion: "v1"}, Status: "Failure", Message: "not found", Reason: metav1.StatusReasonNotFound, Code: 404})
+			return
+		}
+		_ = json.NewEncoder(w).Encode(result)
+	}))
+	t.Cleanup(server.Close)
+	clientset, err := kubernetes.NewForConfig(&rest.Config{Host: server.URL})
+	require.NoError(t, err)
+	f.action = &clusterAction{namespace: "rbd-system", clientset: clientset, client: runtimefake.NewClientBuilder().WithScheme(scheme).WithObjects(f.component).Build()}
+	return f.action
+}
+
+// capability_id: rainbond.upgrade.target-rollout-status
+func TestUpgradeDeploymentStatusRequiresTargetRollout(t *testing.T) {
+	tests := []struct {
+		name   string
+		mutate func(*upgradeStatusFixture)
+		want   string
+	}{
+		{n
```

**File**: `api/model/ability.go` (modified, +18/-4)
```diff
@@ -18,8 +18,22 @@ type AbilityResp struct {
 
 // ComponentStatus holds the status information of a component
 type ComponentStatus struct {
-	Name     string `json:"name"`
-	Status   string `json:"status"` // Completed, Upgrading, Failed
-	Progress int64  `json:"progress"`
-	Message  string `json:"message"`
+	Name               string            `json:"name"`
+	Status             string            `json:"status"` // Completed, Upgrading, Failed
+	Progress           int64             `json:"progress"`
+	Message            string            `json:"message"`
+	TargetImage        string            `json:"target_image"`
+	Generation         int64             `json:"generation"`
+	ObservedGeneration int64             `json:"observed_generation"`
+	PodImages          []UpgradePodImage `json:"pod_images"`
+}
+
+// UpgradePodImage records the image and runtime evidence used to verify a rollout.
+type UpgradePodImage struct {
+	PodName       string `json:"pod_name"`
+	ContainerName string `json:"container_name"`
+	Image         string `json:"image"`
+	RuntimeImage  string `json:"runtime_image"`
+	ImageID       string `json:"image_id"`
+	Ready         bool   `json:"ready"`
 }
```

**File**: `api/model/upgrade.go` (added, +18/-0)
```diff
@@ -0,0 +1,18 @@
+package model
+
+// UpgradeResult reports whether all requested image changes were accepted.
+// Callers must poll status with the same targets before reporting completion.
+type UpgradeResult struct {
+	PreflightCode string                   `json:"preflight_code,omitempty"`
+	Success       bool                     `json:"success"`
+	Components    []UpgradeComponentResult `json:"components"`
+}
+
+// UpgradeComponentResult is the outcome of updating one component specification.
+type UpgradeComponentResult struct {
+	Name        string `json:"name"`
+	TargetImage string `json:"target_image"`
+	Status      string `json:"status"`
+	Message     string `json:"message,omitempty"`
+	Generation  int64  `json:"generation"`
+}
```

---

### Incident Patch 2: `9c726da0` (2026-12-09)
**Commit Message**: fix: validate fresh CNB candidates and manual release intents

Bind fresh online CNB candidates to exact locks, current preparation sources, native runtime receipts and complete generated Core/Console catalogs. Keep legacy recovery evidence test-only and align the reviewed .NET default at 10.0.

Checkpoint explicit manual release intents with reviewed private-source pins and preserve their original mode, notes and immutable candidate identity. Export typed references to original manifest, lock and checksum files with verified workflow/run/attempt provenance.

Validation: full PR CI and all five component image builds passed; local Go build/vet and related tests passed; 824 CNB tests completed with 822 passed and 2 existing skips; Console isolated tests passed. Independent reviews found no remaining P1/P2. The fixed CNB and offline-consumer source combination completed 831 tests with 829 passed and 2 existing skips. Offline consumers are fixed separately in 73472118a760c75cbbb2a34d5c91408731a7362a and release inputs are fixed in da343d6cc76f989269b77bab79a3fdae6cfccbc2.

Real candidate production and acceptance remain separate controlled steps. No release publication is triggered by

**File**: `.github/workflows/cnb-release-continuation.yml` (modified, +2/-2)
```diff
@@ -1,7 +1,7 @@
 name: cnb-release-continuation
 
-# Paused: the formal release no longer resumes through CNB release intents.
-# Run it by hand only while that mechanism is being retired.
+# Manually reconcile explicitly prepared release intents after source review.
+# Full private E2E and the existing release approvals remain required.
 on:
   workflow_dispatch:
 
```

**File**: `.github/workflows/prepare-cnb-release.yml` (modified, +144/-7)
```diff
@@ -8,6 +8,12 @@ on:
       release_intent:
         type: boolean
         default: false
+      mode:
+        type: string
+        default: production
+      notes:
+        type: string
+        default: ''
       version:
         required: true
         type: string
@@ -21,14 +27,33 @@ on:
         type: string
         default: online
     outputs:
+      release_intent_id_ap:
+        description: Original manual intent SHA256 encoded as A-P digits; decode before continuation_id
+        value: ${{ jobs.lock.outputs.release_intent_id_ap }}
       manifest_sha256_ap:
         value: ${{ jobs.finalize.outputs.manifest_sha256_ap }}
       platform_pr_ap:
         value: ${{ jobs.finalize.outputs.platform_pr_ap }}
       console_pr_ap:
         value: ${{ jobs.finalize.outputs.console_pr_ap }}
+      cnb_candidate_ref_ap:
+        description: Original online candidate receipt as an APGZ typed artifact reference
+        value: ${{ jobs.finalize.outputs.cnb_candidate_ref_ap }}
   workflow_dispatch:
     inputs:
+      release_intent:
+        description: Create or resume the original release intent before preparing (does not publish)
+        type: boolean
+        default: false
+      mode:
+        description: Intent continuation mode; production still requires full E2E and release approvals
+        type: choice
+        options: [test, production]
+        default: production
+      notes:
+        description: Release notes recorded by the original intent
+        type: string
+        default: ''
       delivery:
         description: Online runtime readiness or complete offline delivery
         type: choice
@@ -65,6 +90,7 @@ jobs:
     runs-on: ubuntu-24.04
     timeout-minutes: 30
     outputs:
+      release_intent_id_ap: ${{ steps.restore-intent-lock.outputs.intent_id_ap }}
       lock: ${{ steps.payload.outputs.payload }}
       go: ${{ steps.resolve.outputs.go }}
       branch: ${{ steps.resolve.outputs.branch }}
@@ -80,13 +106,73 @@ jobs:
           go-version: '1.27.4'
       - name: Install bootstrap registry inspector
         run: go install github.com/google/go-containerregistry/cmd/crane@v0.20.7
+      - name: Start the explicitly requested manual release intent with reviewed source pins
+        id: start-intent
+        if: inputs.release_intent && github.event_name == 'workflow_dispatch' && startsWith(github.workflow_ref, format('{0}/.github/workflows/prepare-cnb-release.yml@', github.repository))
+        shell: python3 {0}
+        env:
+          GH_TOKEN: ${{ github.token }}
+          VERSION: ${{ inputs.version }}
+          MODE: ${{ inputs.mode || 'production' }}
+          RELEASE_NOTES: ${{ inputs.notes }}
+          DELIVERY: ${{ inputs.delivery }}
+          LOCK_RUN_ID: ${{ inputs.lock_run_id }}
+          REVIEWED_ROI_SOURCE_SHA: ${{ vars.REVIEWED_ROI_SOURCE_SHA }}
+          REVIEWED_E2E_HEAD_SHA: ${{ vars.REVIEWED_E2E_HEAD_SHA }}
+          REVIEWED_E2E_PR: ${{ vars.REVIEWED_E2E_PR }}
+        run: |
+          import os, re, subprocess, sys
+          from pathlib import Path
+          version, mode = os.environ['VERSION'], os.environ['MODE']
+          if not re.fullmatch(r'v[0-9]+\.[0-9]+\.[0-9]+-release', version) or version == 'v0.0.0-release':
+              raise SystemExit('manual release intent requires a concrete release version')
+          if mode not in ('test', 'production'):
+              raise SystemExit('manual release intent mode must be test or production')
+          if mode == 'production' and os.environ['GITHUB_REPOSITORY'] != 'goodrain/rainbond':
+              raise SystemExit('production release intents must originate from goodrain/rainbond')
+          if os.environ['DELIVERY'] != 'online' or os.environ['LOCK_RUN_ID']:
+              raise SystemExit('manual release intent requires online preparation and its own immutable lock')
+          for name in ('REVIEWED_ROI_SOURCE_SHA', 'REVIEWED_E2E_HEAD_SHA'):
+              if not re.fullmatch(r'[0-9a-f]{40}', os.environ.get(name, '')):
+                  raise SystemExit('configure the reviewed immutable source pin in repository variable ' + name)
+          if not re.fullmatch(r'[1-9][0-9]*', os.environ.get('REVIEWED_E2E_PR', '')):
+              raise SystemExit('configure the reviewed E2E pull request in repository variable REVIEWED_E2E_PR')
+          output = Path(os.environ['GITHUB_OUTPUT'])
+          previous_size = output.stat().st_size if output.exists() else 0
+          subprocess.run([sys.executable, 'hack/cnb-release/release_entry.py', 'start',
+                          '--version', version, '--mode', mode], check=True)
+          reply = dict(line.split('=', 1) for line in output.read_bytes()[previous_size:].decode().splitlines() if '=' in line)
+          if not re.fullmatch(r'[0-9a-f]{64}', reply.get('intent_id', '')):
+              raise SystemExit('original release intent identity was not returned')
+          if reply.get('prepare') != 'true':
+              raise S
```

**File**: `hack/cnb-release/README.md` (modified, +121/-13)
```diff
@@ -39,12 +39,14 @@ Run **prepare-cnb-release** with the same `vX.Y.Z-release` that will be passed t
 6. Generate Region's shared language/image catalog and Console image defaults;
    open one PR per repository. The platform PR explicitly lists added/removed
    language versions. Merge both PRs, run the existing full prerelease E2E, and
-   then run **release**. Its gate rejects stale/missing snapshots and changed
-   generated code. Both existing publication approvals remain required.
-7. The release attaches `cnb-release.json` and `.sha256`. The normal ROI follow-up
-   automatically runs its dual-architecture offline packaging on standard GitHub
-   runners. Installers use that exact tag to obtain and verify immutable CNB
-   packages; they do not infer versions from a mutable TOS directory.
+   then supply the exact candidate to the formal release gate. Preparation runs
+   the target-version verifier against both source checkouts before uploading
+   readiness or opening PRs. Both existing publication approvals remain required.
+7. Online readiness does not certify an offline archive. Offline production must
+   consume the same original manifest/lock, role indexes and dependency catalog,
+   produce its own verified archives, and pass the separate offline contract.
+   Installers must verify immutable package identities rather than infer a
+   version from a mutable storage directory.
 
 All compute uses standard GitHub-hosted `ubuntu-24.04` and `ubuntu-24.04-arm`
 runners. Images, each dependency architecture, the complete OCI archive, and
@@ -128,13 +130,18 @@ remains global; this adds no architecture database or new management API.
 Supporting an end-of-life language and providing a security fix are
 separate decisions: a new Builder cannot manufacture an upstream security patch.
 
-This official candidate changes the Go default from 1.25 to 1.26. The pinned
-Go buildpack 4.23.6 (`sha256:ab3e428983a1925b6e581babc916018e87db5ae40ca829563c8838962e2b7e2f`)
-contains Go Distribution 2.11.5: its finished Noble metadata on both amd64 and
-arm64 removes 1.25 and recommends `1.26.*`. Existing components' explicit Go
-versions are not rewritten; an unavailable explicit version still fails rather
-than moving to another line. Future removal of a default requires an explicit
-review of this central policy; preparation keeps its existing rejection gate.
+The 6.13 policy keeps the generated .NET default at **10.0**, with 10.0 as
+its explicitly eligible default, and selects **Go 1.26**. An unavailable .NET
+10.0 fails preparation until its replacement is reviewed. The newly built
+inventory remains authoritative for exact versions and architecture support.
+The preceding 6.12 catalog included Node 18/20; those lines are absent from the
+current upstream-derived catalog and are not restored as unverified EOL choices.
+A project constraint requiring an unavailable line fails its next build. An old
+saved selection may fall back only to a verified, visible, administrator-allowed
+current default that still satisfies the project constraint. PHP currently
+supports amd64 only; use a supported architecture or a Dockerfile/other build
+strategy. A custom Builder whose digest lacks a matching verified inventory has
+capability **unknown** and cannot inherit the official Builder's default proof.
 
 Updating a platform affects subsequent builds. Existing application images and
 running containers receive runtime security fixes only after rebuilding and
@@ -143,6 +150,107 @@ The offline packages cover the CNB environment and its declared dependencies;
 application npm/Maven/Gradle/pip/Go/NuGet dependencies require separately configured
 internal mirrors. They are not automatically crawled from customer source code.
 
+## Manual release-intent preparation
+
+An ordinary preparation produces candidate evidence and PRs. To prepare the
+original intent required by the formal gate, explicitly set
+`release_intent=true`, `mode=production` and the release `notes` on
+`prepare-cnb-release`. This still performs preparation only. Configure all three
+reviewed repository variables first:
+`REVIEWED_ROI_SOURCE_SHA`, `REVIEWED_E2E_HEAD_SHA`, `REVIEWED_E2E_PR`.
+The SHA values are exact reviewed commits; the E2E PR must be merged with that
+reviewed head before the observer accepts its workflow source. Missing pins fail
+before a journal is written. Dispatch inputs cannot replace those pins.
+
+```sh
+gh workflow run prepare-cnb-release.yml --repo goodrain/rainbond --ref main \
+  -f version=v6.13.0-release -f delivery=online -f refresh=true \
+  -f release_intent=true -f mode=production -f notes='<reviewed release notes>'
+```
+
+Use `refresh=true` only for the first preparation before the intent has a pinned
+lock. A retry restores that original lock and must use `refresh=false`; another
+run's `lock_run_id` cannot replace it. An already finalized intent is resumed
+through the continuation rather than rebuilt. The reusable output

```

**File**: `hack/cnb-release/candidate_lock_test.py` (added, +70/-0)
```diff
@@ -0,0 +1,70 @@
+"""Reject stale candidate locks before any native publishing job starts."""
+import copy
+import json
+import tempfile
+import unittest
+from contextlib import ExitStack
+from pathlib import Path
+from unittest.mock import patch
+
+import release
+
+
+# capability_id: rainbond.release.cnb-candidate-lock
+class CandidateLockTests(unittest.TestCase):
+    def lock(self):
+        lock = {'schema_version': 1, 'release': 'v6.13.0-release', 'go_version': '1.27.4',
+                'policy': json.loads((release.HERE / 'policy.json').read_text()),
+                'preparer_sha256': {}, 'worker_sha256': {}, 'buildpacks': {},
+                'php': {'builder': 'upstream'}, 'noble_repair': {'recipe_version': 'current'}}
+        lock['snapshot'] = release.snapshot_id(lock)
+        return lock
+
+    def checked(self, lock, version='v6.13.0-release'):
+        with tempfile.TemporaryDirectory() as folder, ExitStack() as stack:
+            path = Path(folder) / 'lock.json'
+            release.write_json(path, lock)
+            stack.enter_context(patch.object(release, 'verify_preparers', return_value=True))
+            stack.enter_context(patch.object(release.buildkit_proof, 'verify_sources', return_value=True))
+            stack.enter_context(patch.object(release, 'resolve_noble_repair', return_value={'recipe_version': 'current'}))
+            stack.enter_context(patch.object(release, 'resolve_php_repair', return_value=None))
+            return release.load_candidate_lock(path, version)
+
+    def test_accepts_exact_lock_and_rejects_other_release_or_mutated_snapshot(self):
+        lock = self.lock()
+        self.assertEqual(self.checked(lock), lock)
+        with self.assertRaisesRegex(ValueError, 'release'):
+            self.checked(lock, 'v6.14.0-release')
+        lock['go_version'] = '1.27.5'
+        with self.assertRaisesRegex(ValueError, 'snapshot'):
+            self.checked(lock)
+
+    def test_rejects_stale_policy_and_repair_even_with_recomputed_snapshot(self):
+        for key in ('policy', 'noble_repair', 'php'):
+            lock = self.lock()
+            if key == 'policy': lock[key]['defaults']['dotnet'] = '8.0'
+            elif key == 'php': lock[key]['repair'] = {'recipe_version': 'stale'}
+            else: lock[key]['recipe_version'] = 'stale'
+            lock.pop('snapshot')
+            lock['snapshot'] = release.snapshot_id(lock)
+            with self.subTest(key=key), self.assertRaisesRegex(ValueError, 'policy|repair'):
+                self.checked(lock)
+
+    def test_source_changes_are_checked_before_native_jobs(self):
+        with tempfile.TemporaryDirectory() as folder:
+            path = Path(folder) / 'lock.json'
+            release.write_json(path, self.lock())
+            with patch.object(release, 'verify_preparers', side_effect=ValueError('preparation code changed')), \
+                    self.assertRaisesRegex(ValueError, 'preparation code changed'):
+                release.load_candidate_lock(path, 'v6.13.0-release')
+
+    def test_policy_keeps_reviewed_dotnet_ten_default_and_rejects_unreviewed_fallback(self):
+        policy = json.loads((release.HERE / 'policy.json').read_text())
+        languages = {'dotnet': [{'version': v, 'default': False} for v in ('8.0', '9.0', '10.0')]}
+        result = release.apply_defaults(languages, {'dotnet': policy['defaults']['dotnet']},
+                                        eligible=policy.get('default_eligibility'))
+        self.assertEqual([v['version'] for v in result['dotnet'] if v['default']], ['10.0'])
+        with self.assertRaisesRegex(ValueError, 'eligible'):
+            release.apply_defaults({'dotnet': [{'version': '11.0'}]}, {'dotnet': '10.0'},
+                                   declared={'dotnet': {'amd64': ['11.0'], 'arm64': ['11.0']}},
+                                   architectures={'dotnet': ['amd64', 'arm64']}, eligible=policy['default_eligibility'])
```

**File**: `hack/cnb-release/candidate_receipt.py` (added, +174/-0)
```diff
@@ -0,0 +1,174 @@
+#!/usr/bin/env python3
+"""Reference original verified online candidate files without replacing native proof."""
+import argparse
+import hashlib
+import json
+import os
+from pathlib import Path
+import re
+
+import buildkit_proof
+import continuation_contract as contract
+import inventory
+import offline_wire
+import online
+
+KIND = 'rainbond-cnb-online-candidate/v1'
+WORKFLOWS = frozenset(('.github/workflows/prepare-cnb-release.yml', '.github/workflows/release.yml'))
+REFERENCES = ('manifest_ref', 'lock_ref', 'checksum_ref')
+
+
+def _sha(raw):
+    return hashlib.sha256(raw).hexdigest()
+
+
+def _positive(environment, name):
+    value = environment.get(name)
+    if not isinstance(value, str) or not re.fullmatch(r'[1-9][0-9]*', value):
+        raise ValueError('positive workflow or Artifact identity required: ' + name)
+    return int(value)
+
+
+def producer(environment):
+    repository = environment.get('GITHUB_REPOSITORY')
+    contract.require(isinstance(repository, str) and contract.REPOSITORY.fullmatch(repository)
+                     and all(part not in ('.', '..') for part in repository.split('/')),
+                     'invalid candidate producer repository')
+    reference = environment.get('GITHUB_WORKFLOW_REF')
+    match = re.fullmatch(re.escape(repository) + r'/(\.github/workflows/(?:prepare-cnb-release|release)\.yml)@([^@\s]+)',
+                         reference) if isinstance(reference, str) else None
+    contract.require(match is not None, 'candidate requires an exact allowed workflow reference in its own repository')
+    ref = match[2]
+    contract.require(re.fullmatch(r'(?:refs/(?:heads|tags)/[A-Za-z0-9_./+-]+|[a-f0-9]{40})', ref)
+                     and not any(part in ('', '.', '..') for part in ref.split('/')) and not ref.endswith('.'),
+                     'invalid candidate workflow Git reference')
+    identity = {'repository': repository, 'run_id': _positive(environment, 'GITHUB_RUN_ID'),
+                'attempt': _positive(environment, 'GITHUB_RUN_ATTEMPT'),
+                'source_sha': environment.get('GITHUB_SHA'), 'workflow_path': match[1]}
+    contract.validate_identity(identity)
+    return identity
+
+
+def _unlinked(path):
+    path = Path(path).absolute()
+    if any(part == '..' for part in path.parts) or any(p.is_symlink() for p in (path, *path.parents)):
+        raise ValueError('candidate receipt paths must not be linked')
+    return path
+
+
+def _read(path):
+    path = _unlinked(path)
+    if (not path.is_file() or not re.fullmatch(r'[A-Za-z0-9_.-]{1,200}', path.name)
+            or not 0 < path.stat().st_size <= contract.MAX_META):
+        raise ValueError('bounded regular candidate metadata file required')
+    with path.open('rb') as stream:
+        raw = stream.read(contract.MAX_META + 1)
+    if not 0 < len(raw) <= contract.MAX_META:
+        raise ValueError('candidate metadata exceeds its bounded format')
+    return path, raw
+
+
+def _artifact(environment, api, identity):
+    artifact_id = _positive(environment, 'READY_ARTIFACT_ID')
+    name = environment.get('READY_ARTIFACT_NAME')
+    if not isinstance(name, str) or not re.fullmatch(r'[A-Za-z0-9_.-]{1,200}', name):
+        raise ValueError('actual uploaded candidate Artifact name required')
+    base = 'repos/' + identity['repository'] + '/actions/'
+    run = api('GET', base + 'runs/' + str(identity['run_id']) + '/attempts/' + str(identity['attempt']))
+    contract.require(isinstance(run, dict) and type(run.get('id')) is int and run['id'] == identity['run_id']
+                     and type(run.get('run_attempt')) is int and run['run_attempt'] == identity['attempt']
+                     and run.get('head_sha') == identity['source_sha'] and run.get('path') == identity['workflow_path']
+                     and isinstance(run.get('repository'), dict) and run['repository'].get('full_name') == identity['repository']
+                     and run.get('event') == 'workflow_dispatch',
+                     'actual candidate workflow source, event or attempt differs from its producer')
+    row = api('GET', base + 'artifacts/' + str(artifact_id))
+    contract.require(isinstance(row, dict) and type(row.get('id')) is int and row['id'] == artifact_id and row.get('name') == name
+                     and row.get('expired') is False and isinstance(row.get('workflow_run'), dict)
+                     and type(row['workflow_run'].get('id')) is int and row['workflow_run']['id'] == identity['run_id']
+                     and row['workflow_run'].get('head_sha') == identity['source_sha'],
+                     'actual candidate Artifact identity differs from its producer')
+    return {'kind': 'github_artifact', 'repository': identity['repository'], 'run_id': identity['run_id'],
+            'attempt': identity['attempt'], 'artifact_id': artifact_id, 'name': name}
+
+
+def _reference(artifact, path, raw):
+    result = {**artifact, 'file': path.name, 'sha256': _sha(raw)
```

**File**: `hack/cnb-release/candidate_receipt_test.py` (added, +190/-0)
```diff
@@ -0,0 +1,190 @@
+"""Typed candidate receipts retain the original uploaded file bytes and native gate."""
+import contextlib
+import copy
+import io
+import json
+import os
+from pathlib import Path
+import tempfile
+import unittest
+from unittest.mock import patch
+
+import candidate_receipt as receipt
+import continuation_contract as contract
+import offline_wire
+import online_candidate_test as candidates
+import release
+
+
+def environment():
+    return {'GITHUB_REPOSITORY': 'goodrain/rainbond', 'GITHUB_RUN_ID': '500', 'GITHUB_RUN_ATTEMPT': '1',
+            'GITHUB_SHA': 'b' * 40,
+            'GITHUB_WORKFLOW_REF': 'goodrain/rainbond/.github/workflows/prepare-cnb-release.yml@refs/heads/main',
+            'READY_ARTIFACT_ID': '700', 'READY_ARTIFACT_NAME': 'cnb-online-ready-500-1'}
+
+
+def api_fixture(environment, *, mutate=None, mutate_run=None):
+    row = {'id': int(environment['READY_ARTIFACT_ID']), 'name': environment['READY_ARTIFACT_NAME'], 'expired': False,
+           'workflow_run': {'id': int(environment['GITHUB_RUN_ID']), 'head_sha': environment['GITHUB_SHA']}}
+    if mutate: mutate(row)
+    run = {'id': int(environment['GITHUB_RUN_ID']), 'run_attempt': int(environment['GITHUB_RUN_ATTEMPT']),
+           'repository': {'full_name': environment['GITHUB_REPOSITORY']}, 'head_sha': environment['GITHUB_SHA'],
+           'path': environment['GITHUB_WORKFLOW_REF'].split('@')[0].removeprefix(environment['GITHUB_REPOSITORY'] + '/'),
+           'event': 'workflow_dispatch'}
+    if mutate_run: mutate_run(run)
+    def api(method, path):
+        if method == 'GET' and path == ('repos/' + environment['GITHUB_REPOSITORY'] + '/actions/runs/'
+                                      + environment['GITHUB_RUN_ID'] + '/attempts/' + environment['GITHUB_RUN_ATTEMPT']):
+            return run
+        if method != 'GET' or path != 'repos/' + environment['GITHUB_REPOSITORY'] + '/actions/artifacts/' + environment['READY_ARTIFACT_ID']:
+
+            raise AssertionError('unexpected artifact request')
+        return row
+    return api
+
+
+# capability_id: rainbond.release.cnb-candidate-receipt
+class CandidateReceiptTests(unittest.TestCase):
+    def setUp(self):
+        temporary = tempfile.TemporaryDirectory(); self.addCleanup(temporary.cleanup)
+        self.root = Path(temporary.name).resolve()
+        manifest, lock, _ = candidates.OnlineCandidateTests().accepted()
+        self.manifest = self.root / 'cnb-release.json'; self.lock = self.root / 'lock.json'
+        self.manifest.write_bytes(contract_bytes(manifest)); self.lock.write_bytes(candidates.canonical(lock))
+        self.checksum = self.root / 'cnb-release.json.sha256'
+        self.checksum.write_text(release.sha256(self.manifest) + '  cnb-release.json\n')
+        self.env = environment(); self.api = api_fixture(self.env)
+
+    def create(self):
+        return receipt.build_receipt(self.manifest, self.lock, self.env, self.api)
+
+    def test_receipt_binds_exact_original_manifest_lock_checksum_and_actual_producer(self):
+        result = self.create()
+        self.assertEqual(result['kind'], 'rainbond-cnb-online-candidate/v1')
+        self.assertEqual(result['schema_version'], 1)
+        self.assertEqual(result['version'], 'v6.13.0-release')
+        self.assertEqual(result['snapshot'], json.loads(self.manifest.read_bytes())['snapshot'])
+        self.assertEqual(result['producer'], {'repository': 'goodrain/rainbond', 'run_id': 500, 'attempt': 1,
+                                            'source_sha': 'b' * 40,
+                                            'workflow_path': '.github/workflows/prepare-cnb-release.yml'})
+        for key, path in [('manifest_ref', self.manifest), ('lock_ref', self.lock), ('checksum_ref', self.checksum)]:
+            reference = result[key]; self.assertTrue(contract.validate_ref(reference))
+            self.assertEqual(reference, {'kind': 'github_artifact', 'repository': 'goodrain/rainbond',
+                'run_id': 500, 'attempt': 1, 'artifact_id': 700, 'name': 'cnb-online-ready-500-1',
+                'file': path.name, 'sha256': release.sha256(path), 'size': path.stat().st_size})
+
+    def test_reusable_prepare_records_actual_release_caller_and_keeps_it_when_emitting_receipt_ref(self):
+        # Reusable workflow github context retains the dispatching caller run.
+        env = dict(self.env, GITHUB_WORKFLOW_REF='goodrain/rainbond/.github/workflows/release.yml@refs/heads/main')
+        api = api_fixture(env)
+        value = receipt.build_receipt(self.manifest, self.lock, env, api)
+        self.assertEqual(value['producer']['workflow_path'], '.github/workflows/release.yml')
+        self.assertTrue(receipt.validate_receipt(value))
+        output = self.root / 'release-caller-receipt.json'; output.write_bytes(contract_bytes(value))
+        reference = receipt.receipt_reference(output, env, api)
+        self.assertEqual(reference['run_id'], value['producer']['run_id'])
+        self.ass
```

**File**: `hack/cnb-release/candidate_workflow_test.py` (added, +50/-0)
```diff
@@ -0,0 +1,50 @@
+"""Normal candidate preparation must self-verify before publishing PRs."""
+from pathlib import Path
+import unittest
+import yaml
+
+ROOT = Path(__file__).resolve().parents[2]
+
+
+# capability_id: rainbond.release.cnb-candidate-workflow
+class CandidateWorkflowTests(unittest.TestCase):
+    def setUp(self):
+        self.jobs = yaml.safe_load((ROOT / '.github/workflows/prepare-cnb-release.yml').read_text())['jobs']
+
+    def test_restored_lock_is_checked_before_any_native_job(self):
+        steps = self.jobs['lock']['steps']
+        check = next(s for s in steps if 'release.py check-lock' in s.get('run', ''))
+        self.assertIn('--release "$VERSION"', check['run'])
+        self.assertIn('--lock hack/cnb-release/lock.json', check['run'])
+        emit = next(s for s in steps if s.get('id') == 'payload')
+        self.assertLess(steps.index(check), steps.index(emit))
+
+    def test_online_assembly_uses_the_same_restored_lock(self):
+        steps = self.jobs['assemble']['steps']
+        assemble = next(s for s in steps if 'hosted.py assemble-online' in s.get('run', ''))
+        self.assertIn('--lock "$RUNNER_TEMP/lock.json"', assemble['run'])
+
+    def test_exact_candidate_self_check_precedes_any_ready_upload_or_pr(self):
+        steps = self.jobs['finalize']['steps']
+        check = next(s for s in steps if 'release.py verify' in s.get('run', ''))
+        self.assertEqual(check['env']['VERSION'], '${{ inputs.version }}')
+        self.assertEqual(check['env']['DELIVERY'], '${{ inputs.delivery }}')
+        self.assertIn('--release "$VERSION"', check['run'])
+        self.assertIn('--delivery "$DELIVERY"', check['run'])
+        self.assertIn('--console ../console', check['run'])
+        for step in steps:
+            if step.get('uses', '').startswith(('actions/upload-artifact', 'peter-evans/create-pull-request')):
+                self.assertLess(steps.index(check), steps.index(step))
+
+    def test_ready_artifact_preserves_all_original_files_and_exports_typed_receipt(self):
+        steps = self.jobs['finalize']['steps']
+        ready = next(s for s in steps if s.get('id') == 'online-ready-artifact')
+        self.assertEqual(set(ready['with']['path'].split()), {
+            'rainbond/hack/cnb-release/cnb-release.json',
+            'rainbond/hack/cnb-release/cnb-release.json.sha256', 'rainbond/hack/cnb-release/lock.json'})
+        receipt = next(s for s in steps if 'candidate_receipt.py create' in s.get('run', ''))
+        self.assertEqual(receipt['env']['READY_ARTIFACT_ID'], '${{ steps.online-ready-artifact.outputs.artifact-id }}')
+        self.assertLess(steps.index(ready), steps.index(receipt))
+        for step in steps:
+            if step.get('uses', '').startswith('peter-evans/create-pull-request'):
+                self.assertIs(step['with']['signoff'], True)
```

**File**: `hack/cnb-release/catalog_binding_test.py` (added, +114/-0)
```diff
@@ -0,0 +1,114 @@
+"""Bind generated runtime catalogs to the candidate they describe."""
+import copy
+import hashlib
+from pathlib import Path
+import tempfile
+import unittest
+from types import SimpleNamespace
+from unittest.mock import patch
+
+import console_os_metadata
+import platform_sync
+from platform_sync_test import fixture
+from orchestration_test import manifest_fixture
+import release
+
+
+# capability_id: rainbond.cnb-release.catalog-binding
+class CatalogBindingTests(unittest.TestCase):
+    def setUp(self):
+        self.temporary = tempfile.TemporaryDirectory()
+        self.addCleanup(self.temporary.cleanup)
+        self.root = Path(self.temporary.name)
+        self.repo = self.root / 'repo'
+        self.console = self.root / 'console'
+        self.manifest = fixture()
+        self.source = self.console / 'console/utils/cnb_build.py'
+        self.source.parent.mkdir(parents=True)
+        self.source.write_text('DEFAULT_CNB_BUILDER_IMAGE = "old"\nDEFAULT_PHP_CNB_BUILDER_IMAGE = "old-php"\n')
+        for relative, content in release.console_files(self.manifest, self.console).items():
+            (self.console / relative).write_text(content)
+        self.manifest['console_generated_files'] = {'console/utils/cnb_build.py': release.sha256(self.source)}
+        self.generate_platform()
+
+    def generate_platform(self):
+        platform_sync.apply_manifest(self.manifest, self.repo)
+        self.manifest['generated_files'] = {
+            relative: hashlib.sha256(content.encode()).hexdigest()
+            for relative, content in platform_sync.generate_files(self.manifest).items()}
+
+    def test_accepts_exact_core_and_console_catalogs_without_mutating_inputs(self):
+        before = copy.deepcopy(self.manifest)
+        release.verify_generated_catalogs(self.manifest, self.repo, self.console)
+        self.assertEqual(before, self.manifest)
+
+    def test_rejects_omitted_or_unrelated_console_receipt(self):
+        for receipt in ({}, {'unrelated.py': hashlib.sha256(b'fixture').hexdigest()}):
+            with self.subTest(receipt=receipt):
+                self.manifest['console_generated_files'] = receipt
+                self.generate_platform()
+                with self.assertRaisesRegex(ValueError, 'console.*catalog|console.*defaults'):
+                    release.verify_generated_catalogs(self.manifest, self.repo, self.console)
+
+    def test_rejects_stale_console_images_even_if_receipt_was_rehashed(self):
+        self.source.write_text('DEFAULT_CNB_BUILDER_IMAGE = "old"\nDEFAULT_PHP_CNB_BUILDER_IMAGE = "old-php"\n')
+        self.manifest['console_generated_files']['console/utils/cnb_build.py'] = release.sha256(self.source)
+        self.generate_platform()
+        with self.assertRaisesRegex(ValueError, 'console.*defaults|console.*catalog'):
+            release.verify_generated_catalogs(self.manifest, self.repo, self.console)
+
+    def test_requires_exact_platform_generated_file_contract(self):
+        for receipt in ({}, {**self.manifest['generated_files'], 'unrelated.go': 'a' * 64}):
+            with self.subTest(receipt=receipt):
+                self.manifest['generated_files'] = receipt
+                with self.assertRaisesRegex(ValueError, 'platform.*catalog'):
+                    release.verify_generated_catalogs(self.manifest, self.repo)
+
+    def test_rejects_partial_console_os_metadata_binding(self):
+        relative = console_os_metadata.FILES[0]
+        path = self.console / relative
+        path.parent.mkdir(parents=True)
+        path.write_text('fixture signed metadata')
+        self.manifest['console_generated_files'][relative] = release.sha256(path)
+        self.generate_platform()
+        with self.assertRaisesRegex(ValueError, 'console.*catalog'):
+            release.verify_generated_catalogs(self.manifest, self.repo, self.console)
+
+    def test_accepts_complete_console_os_metadata_binding(self):
+        for relative in console_os_metadata.FILES:
+            path = self.console / relative
+            path.parent.mkdir(parents=True, exist_ok=True)
+            path.write_text('fixture signed metadata ' + relative)
+            self.manifest['console_generated_files'][relative] = release.sha256(path)
+        self.generate_platform()
+        release.verify_generated_catalogs(self.manifest, self.repo, self.console)
+
+    def test_prepared_gate_rejects_a_substituted_console_receipt_before_http(self):
+        root = self.root / 'integration'
+        manifest_path, _, _, _ = manifest_fixture(root)
+        repo = root / 'repo'
+        release.finalize(SimpleNamespace(manifest=manifest_path, repo=repo, console=self.console))
+        import json
+        manifest = json.loads(manifest_path.read_text())
+        unrelated = self.console / 'unrelated.py'
+        unrelated.write_text('not the generated runtime defaults')
+        manifest['console_generated_files'] = {'unrelated.py': release.sha256(unrelated)}
+        platform_s
```

---

### Incident Patch 3: `1cd034fc` (2026-12-09)
**Commit Message**: fix: guard required migrations and registry coordination upgrades (#2807)

* fix: fail startup on required language schema migration errors

Signed-off-by: 张启航 <[REDACTED_EMAIL]>

* fix: preflight legacy registry coordination before upgrades

Signed-off-by: 张启航 <[REDACTED_EMAIL]>

* chore: format required migration test imports

Signed-off-by: 张启航 <[REDACTED_EMAIL]>

---------

Signed-off-by: 张启航 <[REDACTED_EMAIL]>
Co-authored-by: 张启航 <[REDACTED_EMAIL]>

**File**: `db/mysql/mysql.go` (modified, +52/-25)
```diff
@@ -48,6 +48,7 @@ type Manager struct {
 	db      *gorm.DB
 	config  config.Config
 	initOne sync.Once
+	initErr error
 	models  []model.Interface
 }
 
@@ -146,7 +147,10 @@ func CreateManager(config config.Config) (*Manager, error) {
 	logrus.Info("register table model")
 	manager.RegisterTableModel()
 	logrus.Info("check table")
-	manager.CheckTable()
+	if err := manager.CheckTable(); err != nil {
+		_ = manager.CloseManager()
+		return nil, fmt.Errorf("required database migration failed: %w", err)
+	}
 	logrus.Debug("mysql db driver create")
 	return manager, nil
 }
@@ -244,9 +248,22 @@ func (m *Manager) RegisterTableModel() {
 }
 
 // CheckTable check and create tables
-func (m *Manager) CheckTable() {
+func (m *Manager) CheckTable() error {
 	m.initOne.Do(func() {
 		for _, md := range m.models {
+			// Only the language catalog is a required 6.13 migration here.
+			// Leave unrelated historical best-effort DDL unchanged.
+			if _, required := md.(*model.EnterpriseLanguageVersion); required {
+				database := m.db
+				if m.config.DBType == "mysql" {
+					database = database.Set("gorm:table_options", "ENGINE=InnoDB charset=utf8mb4")
+				}
+				if err := database.AutoMigrate(md).Error; err != nil {
+					m.initErr = fmt.Errorf("migrate required table %s: %w", md.TableName(), err)
+					return
+				}
+				continue
+			}
 			if !m.db.HasTable(md) {
 				if m.config.DBType == "mysql" {
 					err := m.db.Set("gorm:table_options", "ENGINE=InnoDB charset=utf8mb4").CreateTable(md).Error
@@ -278,30 +295,36 @@ func (m *Manager) CheckTable() {
 				}
 			}
 		}
-		m.patchTable()
+		m.initErr = m.patchTable()
 	})
+	return m.initErr
 }
 
-func (m *Manager) patchTable() {
+func (m *Manager) patchTable() error {
 	count := -1
 	if err := backfillLegacyLongVersionStrategy(m.db); err != nil {
-		logrus.Errorf("backfill legacy language versions error: %s", err.Error())
+		return fmt.Errorf("backfill legacy language versions: %w", err)
 	}
 	if err := deduplicateLanguageVersions(m.db); err != nil {
-		logrus.Errorf("deduplicate enterprise_language_version rows error: %s", err.Error())
+		return fmt.Errorf("deduplicate enterprise_language_version rows: %w", err)
 	}
 	if err := m.patchLanguageVersionUniqueIndex(); err != nil {
-		logrus.Errorf("patch enterprise_language_version unique index error: %s", err.Error())
+		return fmt.Errorf("patch enterprise_language_version unique index: %w", err)
 	}
-	m.db.Model(&model.EnterpriseLanguageVersion{}).Count(&count)
+	if err := m.db.Model(&model.EnterpriseLanguageVersion{}).Count(&count).Error; err != nil {
+		return fmt.Errorf("count language versions: %w", err)
+	}
+	var err error
 	if count == 0 {
-		m.initLanguageVersion()
+		err = m.initLanguageVersion()
 	} else {
-		// Update existing or insert new language versions
-		m.updateLanguageVersions()
+		err = m.updateLanguageVersions()
+	}
+	if err != nil {
+		return fmt.Errorf("initialize language versions: %w", err)
 	}
 	if m.config.DBType == "sqlite" {
-		return
+		return nil
 	}
 	if err := m.db.Exec("alter table tenant_services_envs modify column attr_value text;").Error; err != nil {
 		logrus.Errorf("alter table tenant_services_envs error %s", err.Error())
@@ -340,34 +363,35 @@ func (m *Manager) patchTable() {
 	if err := m.db.Exec("alter table tenant_services_volume_type modify column storage_class_detail longtext;").Error; err != nil {
 		logrus.Errorf("alter table applications error: %s", err.Error())
 	}
+	return nil
 }
 
-func (m *Manager) initLanguageVersion() {
+func (m *Manager) initLanguageVersion() error {
 	versions := allSeedLanguageVersions()
 	dbType := m.db.Dialect().GetName()
 	if dbType == "sqlite3" {
 		for _, version := range versions {
 			if err := m.db.Create(version).Error; err != nil {
-				logrus.Error("batch Update or update k8sResources error:", err)
+				return err
 			}
 		}
-		return
+		return nil
 	}
 	var objects []interface{}
 	for _, version := range versions {
 		objects = append(objects, *version)
 	}
-	if err := gormbulkups.BulkUpsert(m.db, objects, 2000); err != nil {
-		logrus.Errorf("create K8sResource groups in batch failure: %v", err)
-	}
+	return gormbulkups.BulkUpsert(m.db, objects, 2000)
 }
 
-func (m *Manager) updateLanguageVersions() {
+func (m *Manager) updateLanguageVersions() (err error) {
 	versions := slugSeedLanguageVersions()
 	cnbVersions := cnbSeedLanguageVersions()
 	defer func() {
-		if err := syncCNBLanguageVersions(m.db, cnbVersions); err != nil {
-			logrus.Errorf("sync cnb language versions failure: %v", err)
+		if err == nil {
+			if syncErr := syncCNBLanguageVersions(m.db, cnbVersions); syncErr != nil {
+				err = fmt.Errorf("sync CNB language versions: %w", syncErr)
+			}
 		}
 	}()
 
@@ -380,10 +404,12 @@ func (m *Manager) updateLanguageVersions() {
 				if gorm.IsRecordNotFoundError(err) {
 					// Version doesn't exist, create it
 					if err := m.db.Create(version).Error; err != nil {
-						logrus.Errorf("create language version %s-%s error: %v", 
```

**File**: `db/mysql/required_schema_test.go` (added, +188/-0)
```diff
@@ -0,0 +1,188 @@
+package mysql
+
+import (
+	"errors"
+	"path/filepath"
+	"regexp"
+	"strings"
+	"testing"
+
+	"github.com/DATA-DOG/go-sqlmock"
+
+	"github.com/goodrain/rainbond/db/config"
+	"github.com/goodrain/rainbond/db/model"
+	"github.com/goodrain/rainbond/util/constants"
+	"github.com/jinzhu/gorm"
+)
+
+// capability_id: rainbond.database.required-language-migration
+func TestRequiredSchemaFailureIsRetainedUntilManagerRecreated(t *testing.T) {
+	database, err := gorm.Open("sqlite3", filepath.Join(t.TempDir(), "required.db"))
+	if err != nil {
+		t.Fatal(err)
+	}
+	defer database.Close()
+	database.DB().SetMaxOpenConns(1)
+	database.Exec("PRAGMA query_only = ON")
+	manager := &Manager{db: database, config: config.Config{DBType: "sqlite"}, models: []model.Interface{&model.EnterpriseLanguageVersion{}}}
+	if err := manager.CheckTable(); err == nil || !strings.Contains(err.Error(), "enterprise_language_version") {
+		t.Fatalf("required table creation must fail: %v", err)
+	}
+	database.Exec("PRAGMA query_only = OFF")
+	if err := manager.CheckTable(); err == nil {
+		t.Fatal("same failed manager must not report initialization success")
+	}
+	retry := &Manager{db: database, config: config.Config{DBType: "sqlite"}, models: manager.models}
+	if err := retry.CheckTable(); err != nil {
+		t.Fatalf("new initialization after recovery: %v", err)
+	}
+}
+
+// capability_id: rainbond.database.required-language-migration
+func TestRequiredLegacyLanguageMigrationIsReentrant(t *testing.T) {
+	database, err := gorm.Open("sqlite3", filepath.Join(t.TempDir(), "legacy.db"))
+	if err != nil {
+		t.Fatal(err)
+	}
+	defer database.Close()
+	// Representative pre-build_strategy layout, without the composite unique index.
+	if err := database.Exec(`CREATE TABLE enterprise_language_version (ID integer PRIMARY KEY, lang varchar(255), version varchar(255), first_choice bool, file_name varchar(255), system bool, is_show bool)`).Error; err != nil {
+		t.Fatal(err)
+	}
+	for i := 0; i < 2; i++ {
+		if err := database.Exec("INSERT INTO enterprise_language_version (lang,version,first_choice,file_name,system,is_show) VALUES (?,?,?,?,?,?)", "python", "python-legacy", true, "legacy.tar.gz", true, true).Error; err != nil {
+			t.Fatal(err)
+		}
+	}
+	for i := 0; i < 2; i++ {
+		manager := &Manager{db: database, config: config.Config{DBType: "sqlite"}, models: []model.Interface{&model.EnterpriseLanguageVersion{}}}
+		if err := manager.CheckTable(); err != nil {
+			t.Fatal(err)
+		}
+		var rows []model.EnterpriseLanguageVersion
+		if err := database.Where("version = ?", "python-legacy").Find(&rows).Error; err != nil {
+			t.Fatal(err)
+		}
+		if len(rows) != 1 || rows[0].BuildStrategy != "slug" || !rows[0].FirstChoice || !rows[0].IsAllowed || rows[0].FileName != "legacy.tar.gz" {
+			t.Fatalf("legacy data not preserved: %+v", rows)
+		}
+		current := constants.DefaultCNBVersion("golang")
+		if i == 0 {
+			if err := database.Model(&model.EnterpriseLanguageVersion{}).Where("lang = ? AND version = ? AND build_strategy = ?", "golang", current, "cnb").Updates(map[string]interface{}{"is_allowed": false, "is_show": false, "first_choice": false}).Error; err != nil {
+				t.Fatal(err)
+			}
+		} else {
+			var row model.EnterpriseLanguageVersion
+			if err := database.Where("lang = ? AND version = ? AND build_strategy = ?", "golang", current, "cnb").First(&row).Error; err != nil {
+				t.Fatal(err)
+			}
+			if row.IsAllowed || row.Show || row.FirstChoice {
+				t.Fatalf("administrator policy overwritten: %+v", row)
+			}
+		}
+	}
+	if err := database.Create(&model.EnterpriseLanguageVersion{Lang: "python", Version: "python-legacy", BuildStrategy: "slug"}).Error; err == nil {
+		t.Fatal("required unique index must reject duplicate language")
+	}
+}
+
+// capability_id: rainbond.database.required-language-migration
+func TestRequiredLanguageBackfillFailureStopsInitialization(t *testing.T) {
+	database := newLongVersionPatchTestDB(t)
+	defer database.Close()
+	if err := database.Create(&model.EnterpriseLanguageVersion{Lang: "python", Version: "old"}).Error; err != nil {
+		t.Fatal(err)
+	}
+	if err := database.Exec(`CREATE TRIGGER reject_backfill BEFORE UPDATE ON enterprise_language_version BEGIN SELECT RAISE(FAIL, 'injected required migration failure'); END`).Error; err != nil {
+		t.Fatal(err)
+	}
+	manager := &Manager{db: database, config: config.Config{DBType: "sqlite"}, models: []model.Interface{&model.EnterpriseLanguageVersion{}}}
+	if err := manager.CheckTable(); err == nil || !strings.Contains(err.Error(), "backfill") {
+		t.Fatalf("backfill failure was hidden: %v", err)
+	}
+	var count int
+	database.Model(&model.EnterpriseLanguageVersion{}).Count(&count)
+	if count != 1 {
+		t.Fatalf("seeding continued after failed migration: %d rows", count)
+	}
+	database.Exec("DROP TRIGGER reject_backfill")
+	retry := &Manager{db: database, config: config.Config{DBType: "sqlite"}, models: manager.models}
+	if err := retry.CheckTable(); err != nil {
+		t
```

**File**: `pkg/upgradepreflight/registry.go` (added, +393/-0)
```diff
@@ -0,0 +1,393 @@
+// Package upgradepreflight checks prerequisites without modifying an installation.
+package upgradepreflight
+
+import (
+	"bytes"
+	"context"
+	"crypto/hmac"
+	"encoding/base64"
+	"encoding/json"
+	"path"
+	"strings"
+
+	cleanup "github.com/goodrain/rainbond/pkg/cleanup"
+	appsv1 "k8s.io/api/apps/v1"
+	corev1 "k8s.io/api/core/v1"
+	apierrors "k8s.io/apimachinery/pkg/api/errors"
+	"k8s.io/apimachinery/pkg/apis/meta/v1/unstructured"
+	"k8s.io/apimachinery/pkg/util/validation"
+	"sigs.k8s.io/controller-runtime/pkg/client"
+)
+
+// RegistryCoordinationError is safe to return to an upgrade caller. It never
+// contains credential contents or errors returned by the Kubernetes API.
+type RegistryCoordinationError struct {
+	Code    string `json:"code"`
+	Message string `json:"message"`
+}
+
+func (e *RegistryCoordinationError) Error() string { return e.Message }
+func refusal(code, message string) error {
+	return &RegistryCoordinationError{Code: code, Message: message}
+}
+
+// CheckRegistryCoordination must run before any component image is patched.
+// Standard installations need no coordination identity. Existing customized
+// installations must already declare a supported coordinator and its identities;
+// this check never provisions, rotates, or migrates a Secret or storage binding.
+func CheckRegistryCoordination(ctx context.Context, cli client.Client, namespace string) error {
+	if cli == nil || namespace == "" {
+		return refusal("COORDINATION_INSPECTION_FAILED", "Cannot inspect registry coordination; verify the Kubernetes client and namespace before retrying.")
+	}
+	check := &inspection{ctx: ctx, cli: cli, namespace: namespace}
+	hub, err := check.component("rbd-hub", true)
+	if err != nil {
+		return err
+	}
+	templates, err := check.hubTemplates()
+	if err != nil {
+		return err
+	}
+	cfg, configured, err := unstructured.NestedMap(hub.Object, "spec", "registryCoordination")
+	if err != nil {
+		return refusal("COORDINATION_CONFIGURATION_INVALID", "Registry coordination declaration is invalid; repair the existing Operator configuration before upgrading.")
+	}
+	enabled := configured
+	for _, pod := range templates {
+		if hasCoordinator(pod) {
+			enabled = true
+		}
+	}
+	if !enabled {
+		return nil
+	}
+	if !configured {
+		return refusal("COORDINATION_DECLARATION_REQUIRED", "Registry coordinator is enabled without a durable registryCoordination declaration. Preserve the existing identities and storage binding, install a compatible Operator/CRD, and reconcile the declaration before retrying the upgrade.")
+	}
+	scope := cleanup.ConsoleCoordinationScope{Enterprise: stringField(cfg, "enterpriseID"), Region: stringField(cfg, "regionName"), System: true}
+	controlName, permitName := stringField(cfg, "controlSecret"), stringField(cfg, "permitSecret")
+	if !scope.ValidIdentity() || !secretName(controlName) || !secretName(permitName) || controlName == permitName {
+		return refusal("COORDINATION_CONFIGURATION_INVALID", "Registry coordination scope or independent Secret references are invalid; repair the existing declaration before upgrading.")
+	}
+	if len(templates) == 0 {
+		return refusal("COORDINATION_RECONCILE_REQUIRED", "Registry coordinator declaration has no observed workload. Reconcile the compatible Operator and verify the existing coordinator before upgrading.")
+	}
+	for _, pod := range templates {
+		if err = checkCoordinator(pod, cfg, controlName, permitName); err != nil {
+			return err
+		}
+	}
+	console, err := check.component("rbd-app-ui", false)
+	if err != nil {
+		return err
+	}
+	projection, err := componentProjection(console)
+	if err != nil {
+		return err
+	}
+	if !projectionFile(projection, "CLEANUP_SYSTEM_COORDINATION_FILE", controlName, "console.json", true) {
+		return refusal("COORDINATION_CONSOLE_PROJECTION_REQUIRED", "Console must declare CLEANUP_SYSTEM_COORDINATION_FILE with a dedicated read-only console.json projection from the existing control Secret in rbd-app-ui. Reconcile it before retrying; do not replace the control key.")
+	}
+	api, err := check.component("rbd-api", false)
+	if err != nil {
+		return err
+	}
+	apiProjection, err := componentProjection(api)
+	if err != nil {
+		return err
+	}
+	if !projectionFile(apiProjection, "CLEANUP_REGISTRY_PERMIT_KEY_FILE", permitName, "key", true) {
+		return refusal("COORDINATION_PERMIT_PROJECTION_REQUIRED", "Core API must declare CLEANUP_REGISTRY_PERMIT_KEY_FILE with a read-only projection of the existing independent permit Secret in rbd-api. Reconcile it before retrying.")
+	}
+
+	if err = check.workloadProjection("rbd-app-ui", "CLEANUP_SYSTEM_COORDINATION_FILE", controlName, "console.json"); err != nil {
+		return err
+	}
+	if err = check.workloadProjection("rbd-api", "CLEANUP_REGISTRY_PERMIT_KEY_FILE", permitName, "key"); err != nil {
+		return err
+	}
+	control, err := check.secret(controlName)
+	if err != nil {
+		return err
+	}
+	permit, err := check.secret(permitName)
+	if err != nil {
+		return 
```

**File**: `pkg/upgradepreflight/registry_test.go` (added, +310/-0)
```diff
@@ -0,0 +1,310 @@
+package upgradepreflight
+
+import (
+	"bytes"
+	"context"
+	"encoding/base64"
+	"encoding/json"
+	"errors"
+	"strings"
+	"testing"
+
+	appsv1 "k8s.io/api/apps/v1"
+	corev1 "k8s.io/api/core/v1"
+	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
+	"k8s.io/apimachinery/pkg/apis/meta/v1/unstructured"
+	"k8s.io/apimachinery/pkg/runtime"
+	"k8s.io/apimachinery/pkg/runtime/schema"
+	"k8s.io/apimachinery/pkg/types"
+	"sigs.k8s.io/controller-runtime/pkg/client"
+	"sigs.k8s.io/controller-runtime/pkg/client/fake"
+)
+
+const testNamespace = "system"
+
+func component(name string, spec map[string]interface{}) *unstructured.Unstructured {
+	return &unstructured.Unstructured{Object: map[string]interface{}{
+		"apiVersion": "rainbond.io/v1alpha1", "kind": "RbdComponent",
+		"metadata": map[string]interface{}{"name": name, "namespace": testNamespace}, "spec": spec,
+	}}
+}
+
+func registryFixture(t *testing.T) (client.Client, []client.Object) {
+	t.Helper()
+	key, permit := bytes.Repeat([]byte{'c'}, 64), bytes.Repeat([]byte{'p'}, 64)
+	document, err := json.Marshal(map[string]string{"enterprise": "enterprise", "region": "region", "key": base64.StdEncoding.EncodeToString(key)})
+	if err != nil {
+		t.Fatal(err)
+	}
+	cfg := map[string]interface{}{"enterpriseID": "enterprise", "regionName": "region", "controlSecret": "control", "permitSecret": "permit", "storageID": "store", "generation": "one", "volumeUID": "volume", "registryPath": "/var/lib/registry"}
+	sidecar := corev1.Container{Name: "registry-coordinator", Command: []string{"/registry-coordinator"}, Args: []string{"--console-system-identity=true", "--console-enterprise=enterprise", "--console-region=region", "--storage-id=store", "--storage-generation=one", "--volume-uid=volume", "--registry-path=/var/lib/registry", "--credential-file=/control/key", "--permit-key-file=/permit/key"}, VolumeMounts: []corev1.VolumeMount{{Name: "control", MountPath: "/control", ReadOnly: true}, {Name: "permit", MountPath: "/permit", ReadOnly: true}}}
+	volumes := []corev1.Volume{secretVolume("control", "control", "key"), secretVolume("permit", "permit", "key")}
+	hub := &appsv1.Deployment{ObjectMeta: metav1.ObjectMeta{Name: "rbd-hub", Namespace: testNamespace}, Spec: appsv1.DeploymentSpec{Template: corev1.PodTemplateSpec{Spec: corev1.PodSpec{Containers: []corev1.Container{{Name: "rbd-hub"}, sidecar}, Volumes: volumes}}}}
+	console := corev1.Container{Name: "rbd-app-ui", Env: []corev1.EnvVar{{Name: "CLEANUP_SYSTEM_COORDINATION_FILE", Value: "/identity/console.json"}}, VolumeMounts: []corev1.VolumeMount{{Name: "identity", MountPath: "/identity", ReadOnly: true}}}
+	consoleVolumes := []corev1.Volume{secretVolume("identity", "control", "console.json")}
+	api := corev1.Container{Name: "rbd-api", Env: []corev1.EnvVar{{Name: "CLEANUP_REGISTRY_PERMIT_KEY_FILE", Value: "/permit/key"}}, VolumeMounts: []corev1.VolumeMount{{Name: "permit", MountPath: "/permit", ReadOnly: true}}}
+	apiVolumes := []corev1.Volume{secretVolume("permit", "permit", "key")}
+	projectionSpec := func(c corev1.Container, vols []corev1.Volume) map[string]interface{} {
+		raw, e := json.Marshal(map[string]interface{}{"env": c.Env, "volumeMounts": c.VolumeMounts, "volumes": vols})
+		if e != nil {
+			t.Fatal(e)
+		}
+		var spec map[string]interface{}
+		if e = json.Unmarshal(raw, &spec); e != nil {
+			t.Fatal(e)
+		}
+		return spec
+	}
+	yes := true
+	objects := []client.Object{component("rbd-hub", map[string]interface{}{"registryCoordination": cfg}), hub,
+		component("rbd-app-ui", projectionSpec(console, consoleVolumes)), component("rbd-api", projectionSpec(api, apiVolumes)),
+		&corev1.Secret{ObjectMeta: metav1.ObjectMeta{Name: "control", Namespace: testNamespace}, Immutable: &yes, Data: map[string][]byte{"key": key, "console.json": document}},
+		&corev1.Secret{ObjectMeta: metav1.ObjectMeta{Name: "permit", Namespace: testNamespace}, Immutable: &yes, Data: map[string][]byte{"key": permit}},
+		&appsv1.Deployment{ObjectMeta: metav1.ObjectMeta{Name: "rbd-app-ui", Namespace: testNamespace}, Spec: appsv1.DeploymentSpec{Template: corev1.PodTemplateSpec{Spec: corev1.PodSpec{Containers: []corev1.Container{console}, Volumes: consoleVolumes}}}},
+		&appsv1.Deployment{ObjectMeta: metav1.ObjectMeta{Name: "rbd-api", Namespace: testNamespace}, Spec: appsv1.DeploymentSpec{Template: corev1.PodTemplateSpec{Spec: corev1.PodSpec{Containers: []corev1.Container{api}, Volumes: apiVolumes}}}},
+	}
+	return newClient(t, objects...), objects
+}
+
+func secretVolume(name, secret, key string) corev1.Volume {
+	return corev1.Volume{Name: name, VolumeSource: corev1.VolumeSource{Secret: &corev1.SecretVolumeSource{SecretName: secret, Items: []corev1.KeyToPath{{Key: key, Path: key}}}}}
+}
+
+func newClient(t *testing.T, objects ...client.Object) client.Client {
+	t.Helper()
+	scheme := runtime.NewScheme()
+	if err := corev1.AddToScheme(scheme); err != nil {
+		t.Fatal(err)
+	}
+	if err := appsv1.AddToScheme(scheme); err != nil {
+		t.Fata
```

**File**: `test-manifest.json` (modified, +34/-0)
```diff
@@ -5433,6 +5433,23 @@
       "test_type": "regression",
       "status": "active"
     },
+    {
+      "id": "rainbond.database.required-language-migration",
+      "title": "Required language schema migration fails closed and supports retry",
+      "title_zh": "Required language schema migration fails closed and supports retry",
+      "interface_type": "workflow",
+      "interface": "mysql.Manager.CheckTable",
+      "code_paths": [
+        "db/mysql/mysql.go"
+      ],
+      "tests": [
+        {
+          "path": "db/mysql/required_schema_test.go"
+        }
+      ],
+      "test_type": "regression",
+      "status": "active"
+    },
     {
       "id": "rainbond.delivery.default-publish-registry",
       "title": "Publish delivery artifacts to the configured registry instead of read-only sources",
@@ -11785,6 +11802,23 @@
       "test_type": "regression",
       "status": "active"
     },
+    {
+      "id": "rainbond.upgrade.registry-coordination-preflight",
+      "title": "Block unsafe legacy registry coordination before image changes",
+      "title_zh": "Block unsafe legacy registry coordination before image changes",
+      "interface_type": "package_function",
+      "interface": "upgradepreflight.CheckRegistryCoordination",
+      "code_paths": [
+        "pkg/upgradepreflight/registry.go"
+      ],
+      "tests": [
+        {
+          "path": "pkg/upgradepreflight/registry_test.go"
+        }
+      ],
+      "test_type": "regression",
+      "status": "active"
+    },
     {
       "id": "rainbond.util.array-deduplicate",
       "title": "Deduplicate string slices while preserving non-empty entries",
```

**File**: `test-manifest.md` (modified, +22/-0)
```diff
@@ -275,6 +275,7 @@
 | rainbond.config-files.read-npmrc | 读取源码中的 npmrc 内容 | active | regression | builder/parser/code.ConfigFiles.GetNpmrcContent | builder/parser/code/config_files_test.go::TestConfigFiles_GetNpmrcContent |
 | rainbond.config-files.read-yarnrc | 读取源码中的 yarnrc 内容 | active | regression | builder/parser/code.ConfigFiles.GetYarnrcContent | builder/parser/code/config_files_test.go::TestConfigFiles_GetYarnrcContent |
 | rainbond.config-files.resolve-relevant-file | 为包管理器选择相关配置文件 | active | regression | builder/parser/code.ConfigFiles.GetRelevantConfigFile | builder/parser/code/config_files_test.go::TestConfigFiles_GetRelevantConfigFile |
+| rainbond.database.required-language-migration | Required language schema migration fails closed and supports retry | active | regression | mysql.Manager.CheckTable | db/mysql/required_schema_test.go |
 | rainbond.delivery.default-publish-registry | 交付产物默认发布到平台仓库而非只读镜像源 | active | regression | api/handler/share.prepareArtifactShare | api/handler/share/artifact_share_test.go::TestArtifactShareUsesConfiguredRegistryInsteadOfSourceHost<br>api/handler/share/artifact_share_test.go::TestArtifactShareDefaultRegistryDoesNotChangeSlugDestinations |
 | rainbond.dockerfile-build.proxy-env-inheritance | Dockerfile BuildKit proxy environment inheritance | active | regression | builder/build.buildKitProxyEnvVars | builder/build/dockerfile_build_test.go::TestBuildKitProxyEnvVars |
 | rainbond.dockerfile-build.registry-mirror-toml | Render BuildKit TOML with optional registry mirrors | active | regression | builder/sources.buildKitTomlContent | builder/sources/buildkit_toml_test.go::TestBuildKitTomlContent<br>builder/sources/buildkit_toml_test.go::TestBuildKitTomlContentLegacyEquivalence |
@@ -601,6 +602,7 @@
 | rainbond.upgrade-configmap-aggregates-create-update-errors | Aggregate ConfigMap create/update errors during upgrade | active | regression | worker/appm/controller.upgradeController.upgradeConfigMap | worker/appm/controller/upgrade_test.go::TestUpgradeConfigMapErrorAggregation |
 | rainbond.upgrade-configmap-preserves-resource-version | Use observed ConfigMap versions and retain data on failed updates | active | regression | worker/appm/controller.upgradeController.upgradeConfigMap | worker/appm/controller/upgrade_test.go::TestUpgradeConfigMapUsesCurrentVersionAndRetriesConflicts<br>worker/appm/controller/upgrade_test.go::TestUpgradeConfigMapUpdateFailurePreservesExistingData |
 | rainbond.upgrade-service-aggregates-create-update-errors | Aggregate Service create/update errors during upgrade | active | regression | worker/appm/controller.upgradeController.upgradeService | worker/appm/controller/upgrade_test.go::TestUpgradeServiceErrorAggregation |
+| rainbond.upgrade.registry-coordination-preflight | Block unsafe legacy registry coordination before image changes | active | regression | upgradepreflight.CheckRegistryCoordination | pkg/upgradepreflight/registry_test.go |
 | rainbond.util.array-deduplicate | 对字符串切片去重并保留非空元素 | active | regression | util.Deweight | util/comman_test.go::TestDeweight |
 | rainbond.util.bytes-equality | 比较字节切片是否完全相等并区分 nil 情况 | active | regression | util.BytesSliceEqual | util/bytes_test.go::TestBytesSliceEqual |
 | rainbond.util.bytes-to-string | 使用零拷贝辅助将字节切片转换为字符串 | active | regression | util.ToString | util/bytes_test.go::TestToString |
@@ -3643,6 +3645,16 @@
 - 代码路径: `builder/parser/code/config_files.go`
 - 测试路径: `builder/parser/code/config_files_test.go::TestConfigFiles_GetRelevantConfigFile`
 
+### Required language schema migration fails closed and supports retry
+
+- Capability ID: `rainbond.database.required-language-migration`
+- 状态: `active`
+- 测试类型: `regression`
+- 接口类型: `workflow`
+- 业务入口: `mysql.Manager.CheckTable`
+- 代码路径: `db/mysql/mysql.go`
+- 测试路径: `db/mysql/required_schema_test.go`
+
 ### 交付产物默认发布到平台仓库而非只读镜像源
 
 - Capability ID: `rainbond.delivery.default-publish-registry`
@@ -6903,6 +6915,16 @@
 - 代码路径: `worker/appm/controller/upgrade.go`
 - 测试路径: `worker/appm/controller/upgrade_test.go::TestUpgradeServiceErrorAggregation`
 
+### Block unsafe legacy registry coordination before image changes
+
+- Capability ID: `rainbond.upgrade.registry-coordination-preflight`
+- 状态: `active`
+- 测试类型: `regression`
+- 接口类型: `package_function`
+- 业务入口: `upgradepreflight.CheckRegistryCoordination`
+- 代码路径: `pkg/upgradepreflight/registry.go`
+- 测试路径: `pkg/upgradepreflight/registry_test.go`
+
 ### 对字符串切片去重并保留非空元素
 
 - Capability ID: `rainbond.util.array-deduplicate`
```

#### Recent Merged Pull Requests:
- **PR #2815** (2026-12-09): fix: isolate CNB candidate release helper imports (@ZhangSetSail)
- **PR #2814** (2026-12-09): test: bind genuine signed wrong-architecture acceptance assets (@ZhangSetSail)
- **PR #2812** (2026-12-09): test: add real MySQL upgrade acceptance (@ZhangSetSail)
- **PR #2810** (2026-12-09): feat: complete offline acceptance asset production inputs (@ZhangSetSail)
- **PR #2809** (2026-12-09): fix: validate fresh CNB candidates and manual release intents (@ZhangSetSail)
- **PR #2808** (2026-12-09): fix: verify online upgrades against target rollout evidence (@ZhangSetSail)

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

## X. verify online upgrade results and protect in-memory MQ

**RULE**:
When implementing operations in `api/controller/cluster.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in goodrain/rainbond. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `433f119c`: verify online upgrade results and protect in-memory MQ. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `api/controller/cluster.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	"errors"
	"sort"
	"github.com/distribution/reference"
	"github.com/goodrain/rainbond/config/configs"
	"github.com/goodrain/rainbond/pkg/upgradepreflight"
	"k8s.io/apimachinery/pkg/util/validation"
	upgradeClient        k8sclient.Client
	upgradePreflight     func(context.Context, k8sclient.Client, string) error
	upgradeStatusHandler handler.ClusterHandler
// Upgrade changes the requested component images. Accepted does not mean rolled out.
	var targets map[string]string
	decoder := json.NewDecoder(http.MaxBytesReader(w, r.Body, 64*1024))
	if err := decoder.Decode(&targets); err != nil {
		httputil.ReturnError(r, w, http.StatusBadRequest, "invalid upgrade targets")
		return
	}
	var extra interface{}
	if err := decoder.Decode(&extra); err != io.EOF || validateUpgradeTargets(targets) != nil {
		httputil.ReturnError(r, w, http.StatusBadRequest, "invalid upgrade targets")
		return
	}
	cli := c.upgradeClient
	if cli == nil {
		cli = k8s.Default().K8sClient
	}
	namespace := utils.GetenvDefault("RBD_NAMESPACE", constants.Namespace)
	if configuration := configs.Default(); configuration != nil && configuration.PublicConfig != nil && configuration.PublicConfig.RbdNamespace != "" {
		namespace
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Upgrade 自动升级集群端的镜像
	body := make(map[string]string)
	err := json.NewDecoder(r.Body).Decode(&body)
	if err != nil {
		httputil.ReturnBcodeError(r, w, err)
	res := make([]string, 0)
	for k, v := range body {
		var cpt v1alpha1.RbdComponent
		err := k8s.Default().K8sClient.Get(context.Background(),
			types.NamespacedName{Namespace: utils.GetenvDefault("RBD_NAMESPACE", constants.Namespace), Name: k}, &cpt)
		if err != nil {
			res = append(res, fmt.Sprintf(`%s获取异常%s`, k, err.Error()))
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `433f119c` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
