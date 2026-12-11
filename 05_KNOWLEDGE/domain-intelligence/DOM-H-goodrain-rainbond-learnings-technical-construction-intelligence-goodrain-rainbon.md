# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: goodrain-rainbond-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "goodrain-rainbond-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T18:40:33.166Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-goodrain-rainbond-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [goodrain-rainbond-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T18:40:33.166Z`  
> **Learning ID**: `LEARN-EVO-goodrain-rainbond-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: B (Product Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), C (Market & Business Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), E (Creative Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 65%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from goodrain-rainbond-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/goodrain-rainbond-learnings.md`  
> **Source**: github ([https://github.com/goodrain/rainbond](https://github.com/goodrain/rainbond))  
> **Source Version**: `664d507a`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-11T18:40:24.963Z  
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
> **Harvest Timestamp**: 2026-12-11T18:40:24.959Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `goodrain/rainbond`
- **Description**: Rainbond is an open-source container platform that requires no Kubernetes expertise. Its core capabilities are 100% open source.  It abstracts away infrastructure complexity and provides a unified way to deploy and manage business applications, AI-generated projects, open-source AI software, and large language model services. AI helps teams deploy 
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 6322 stars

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

### Incident Patch 1: `664d507a` (2026-12-11)
**Commit Message**: fix(cnb): throttle concurrent WAN tosutil uploads and retry timeouts (#2850)

Signed-off-by: 张启航 <[REDACTED_EMAIL]>
Co-authored-by: 张启航 <[REDACTED_EMAIL]>

**File**: `hack/cnb-release/pipeline.py` (modified, +16/-5)
```diff
@@ -1011,19 +1011,30 @@ def _download_verified(uri: str, expected_checksum: str, expected_sha256: str, d
     raise RuntimeError(str(last_error))
 
 
+_TOS_UPLOAD_SEMAPHORE = threading.Semaphore(4)
+
+
 def _tos_cp(tosutil: str, conf: Path, src: str, dst: str, *, retries: int = 3):
+    local_upload = not src.startswith('tos://')
     cmd = [tosutil, 'cp', src, dst, '-conf=' + str(conf)]
-    if not src.startswith('tos://'):
-        cmd.append('-p=4')
+    if local_upload:
+        cmd.append('-p=8')
+    timeout = 1800 if local_upload else 600
     last_err = None
     for attempt in range(1, retries + 1):
         try:
-            run_cmd(cmd, timeout=900)
+            if local_upload:
+                with _TOS_UPLOAD_SEMAPHORE:
+                    run_cmd(cmd, timeout=timeout)
+            else:
+                run_cmd(cmd, timeout=timeout)
             return
-        except RuntimeError as err:
+        except (RuntimeError, subprocess.TimeoutExpired) as err:
             last_err = err
             if attempt < retries:
-                time.sleep(2 * attempt)
+                delay = 5 * attempt
+                print(f'[tos-cp] retry {attempt}/{retries} for {dst} ({err}); sleeping {delay}s')
+                time.sleep(delay)
                 continue
             raise
     raise last_err
```

---

### Incident Patch 2: `da0edaff` (2026-12-11)
**Commit Message**: fix(cnb): harden Maven 429 fallback and retry Aliyun ACR login (#2849)

Signed-off-by: 张启航 <[REDACTED_EMAIL]>
Co-authored-by: 张启航 <[REDACTED_EMAIL]>

**File**: `.github/workflows/prepare-cnb-release.yml` (modified, +52/-20)
```diff
@@ -79,11 +79,19 @@ jobs:
           password: ${{ secrets.DOCKER_PASSWORD }}
 
       - name: Authenticate Aliyun ACR
-        uses: docker/login-action@v3
-        with:
-          registry: registry.cn-hangzhou.aliyuncs.com
-          username: ${{ secrets.DOMESTIC_DOCKER_USERNAME }}
-          password: ${{ secrets.DOMESTIC_DOCKER_PASSWORD }}
+        env:
+          ACR_USERNAME: ${{ secrets.DOMESTIC_DOCKER_USERNAME }}
+          ACR_PASSWORD: ${{ secrets.DOMESTIC_DOCKER_PASSWORD }}
+        run: |
+          set -euo pipefail
+          for attempt in 1 2 3 4 5; do
+            if printf '%s\n' "$ACR_PASSWORD" | docker login registry.cn-hangzhou.aliyuncs.com --username "$ACR_USERNAME" --password-stdin; then
+              exit 0
+            fi
+            echo "Aliyun ACR login attempt ${attempt}/5 failed; retrying in $((attempt * 5))s..." >&2
+            sleep $((attempt * 5))
+          done
+          exit 1
 
       - name: Resolve latest official upstream CNB and BuildKit versions
         env:
@@ -259,11 +267,19 @@ jobs:
           password: ${{ secrets.DOCKER_PASSWORD }}
 
       - name: Authenticate Aliyun ACR
-        uses: docker/login-action@v3
-        with:
-          registry: registry.cn-hangzhou.aliyuncs.com
-          username: ${{ secrets.DOMESTIC_DOCKER_USERNAME }}
-          password: ${{ secrets.DOMESTIC_DOCKER_PASSWORD }}
+        env:
+          ACR_USERNAME: ${{ secrets.DOMESTIC_DOCKER_USERNAME }}
+          ACR_PASSWORD: ${{ secrets.DOMESTIC_DOCKER_PASSWORD }}
+        run: |
+          set -euo pipefail
+          for attempt in 1 2 3 4 5; do
+            if printf '%s\n' "$ACR_PASSWORD" | docker login registry.cn-hangzhou.aliyuncs.com --username "$ACR_USERNAME" --password-stdin; then
+              exit 0
+            fi
+            echo "Aliyun ACR login attempt ${attempt}/5 failed; retrying in $((attempt * 5))s..." >&2
+            sleep $((attempt * 5))
+          done
+          exit 1
 
       - name: Run native amd64 pack build and runtime smoke tests
         run: |
@@ -321,11 +337,19 @@ jobs:
           password: ${{ secrets.DOCKER_PASSWORD }}
 
       - name: Authenticate Aliyun ACR
-        uses: docker/login-action@v3
-        with:
-          registry: registry.cn-hangzhou.aliyuncs.com
-          username: ${{ secrets.DOMESTIC_DOCKER_USERNAME }}
-          password: ${{ secrets.DOMESTIC_DOCKER_PASSWORD }}
+        env:
+          ACR_USERNAME: ${{ secrets.DOMESTIC_DOCKER_USERNAME }}
+          ACR_PASSWORD: ${{ secrets.DOMESTIC_DOCKER_PASSWORD }}
+        run: |
+          set -euo pipefail
+          for attempt in 1 2 3 4 5; do
+            if printf '%s\n' "$ACR_PASSWORD" | docker login registry.cn-hangzhou.aliyuncs.com --username "$ACR_USERNAME" --password-stdin; then
+              exit 0
+            fi
+            echo "Aliyun ACR login attempt ${attempt}/5 failed; retrying in $((attempt * 5))s..." >&2
+            sleep $((attempt * 5))
+          done
+          exit 1
 
       - name: Run native arm64 pack build and runtime smoke tests
         run: |
@@ -405,11 +429,19 @@ jobs:
           chmod +x "$RUNNER_TEMP/tosutil"
 
       - name: Authenticate Aliyun ACR
-        uses: docker/login-action@v3
-        with:
-          registry: registry.cn-hangzhou.aliyuncs.com
-          username: ${{ secrets.DOMESTIC_DOCKER_USERNAME }}
-          password: ${{ secrets.DOMESTIC_DOCKER_PASSWORD }}
+        env:
+          ACR_USERNAME: ${{ secrets.DOMESTIC_DOCKER_USERNAME }}
+          ACR_PASSWORD: ${{ secrets.DOMESTIC_DOCKER_PASSWORD }}
+        run: |
+          set -euo pipefail
+          for attempt in 1 2 3 4 5; do
+            if printf '%s\n' "$ACR_PASSWORD" | docker login registry.cn-hangzhou.aliyuncs.com --username "$ACR_USERNAME" --password-stdin; then
+              exit 0
+            fi
+            echo "Aliyun ACR login attempt ${attempt}/5 failed; retrying in $((attempt * 5))s..." >&2
+            sleep $((attempt * 5))
+          done
+          exit 1
 
       - name: Guard production mode to default branch
         if: inputs.mode == 'production' && (github.repository != 'goodrain/rainbond' || github.ref != 'refs/heads/main')
```

**File**: `hack/cnb-release/pipeline.py` (modified, +67/-24)
```diff
@@ -28,6 +28,7 @@
 import sys
 import tarfile
 import tempfile
+import threading
 import time
 import tomllib
 import urllib.error
@@ -938,36 +939,73 @@ def _http_head_ok(url: str, timeout: int = 30) -> bool:
         return False
 
 
-def _download_verified(uri: str, expected_checksum: str, expected_sha256: str, dest: Path, retries: int = 3) -> str:
+_HOST_SEMAPHORES_LOCK = threading.Lock()
+_HOST_SEMAPHORES: dict[str, threading.Semaphore] = {}
+
+
+def _host_semaphore(url: str, limit: int = 2) -> threading.Semaphore:
+    host = (urllib.parse.urlparse(url).hostname or '').lower()
+    with _HOST_SEMAPHORES_LOCK:
+        sem = _HOST_SEMAPHORES.get(host)
+        if sem is None:
+            sem = threading.Semaphore(limit)
+            _HOST_SEMAPHORES[host] = sem
+        return sem
+
+
+def _download_candidates(uri: str) -> list[str]:
+    urls = [uri]
+    maven_prefix = 'https://repo1.maven.org/maven2/'
+    if uri.startswith(maven_prefix):
+        urls.append('https://maven.aliyun.com/repository/central/' + uri[len(maven_prefix):])
+    return urls
+
+
+def _retry_delay(err: Exception, attempt: int) -> float:
+    if isinstance(err, urllib.error.HTTPError) and err.code in (429, 503):
+        raw = err.headers.get('Retry-After') if err.headers else None
+        if raw and raw.strip().isdigit():
+            return float(max(2, min(60, int(raw.strip()))))
+        return float(min(60, 5 * (2 ** (attempt - 1))))
+    return float(min(30, 3 * attempt))
+
+
+def _download_verified(uri: str, expected_checksum: str, expected_sha256: str, dest: Path, retries: int = 6) -> str:
     algo, expected_hex = expected_checksum.split(':', 1)
     require(algo in ('sha256', 'sha512'), f'unsupported checksum algorithm: {expected_checksum}')
+    candidates = _download_candidates(uri)
     last_error = None
     for attempt in range(1, retries + 1):
+        target_uri = candidates[(attempt - 1) % len(candidates)]
         try:
-            req = urllib.request.Request(uri, headers={'User-Agent': 'rainbond-cnb-pipeline/2'})
-            with inventory._safe_open(req, timeout=300) as resp, dest.open('wb') as out:
-                h256 = hashlib.sha256()
-                h512 = hashlib.sha512()
-                while True:
-                    chunk = resp.read(1024 * 1024)
-                    if not chunk:
-                        break
-                    out.write(chunk)
-                    h256.update(chunk)
-                    h512.update(chunk)
+            with _host_semaphore(target_uri):
+                req = urllib.request.Request(target_uri, headers={'User-Agent': 'curl/8.5.0'})
+                with inventory._safe_open(req, timeout=300) as resp, dest.open('wb') as out:
+                    h256 = hashlib.sha256()
+                    h512 = hashlib.sha512()
+                    while True:
+                        chunk = resp.read(1024 * 1024)
+                        if not chunk:
+                            break
+                        out.write(chunk)
+                        h256.update(chunk)
+                        h512.update(chunk)
             got256 = h256.hexdigest()
             got512 = h512.hexdigest()
             actual = got256 if algo == 'sha256' else got512
             if actual != expected_hex:
-                raise ValueError(f'checksum mismatch for {uri}: got {algo}:{actual}, expected {expected_checksum}')
+                raise ValueError(f'checksum mismatch for {target_uri}: got {algo}:{actual}, expected {expected_checksum}')
             if expected_sha256 and got256 != expected_sha256:
-                raise ValueError(f'sha256 mismatch for {uri}: got {got256}, expected {expected_sha256}')
+                raise ValueError(f'sha256 mismatch for {target_uri}: got {got256}, expected {expected_sha256}')
             return got256
         except (urllib.error.URLError, OSError, ValueError) as err:
             last_error = err
             dest.unlink(missing_ok=True)
             if attempt < retries:
-                time.sleep(2 * attempt)
+                next_uri = candidates[attempt % len(candidates)]
+                delay = 1.0 if next_uri != target_uri else _retry_delay(err, attempt)
+                print(f'[download] retry {attempt}/{retries} for {target_uri} ({err}); sleeping {delay:.0f}s -> {next_uri}')
+                time.sleep(delay)
                 continue
             raise RuntimeError(f'failed downloading {uri} after {retries} attempts: {err}') from None
     raise RuntimeError(str(last_error))
@@ -1097,15 +1135,20 @@ def sync_one(idx_art):
         with ThreadPoolExecutor(max_workers=max(1, args.workers)) as pool:
             futures = [pool.submit(sync_one, (i, art)) for i, art in enumerate(artifacts)]
             done = 0
-            for fut in as_completed(futures):
-                idx, verified_sha, status = fut.result()
-                artifacts[idx]['sha256'] = verified_sha
-                counts[status] += 1
-                done += 1

```

**File**: `hack/cnb-release/pipeline_test.py` (modified, +36/-0)
```diff
@@ -307,6 +307,42 @@ def test_prepare_cnb_release_workflow_is_clean_fast_and_safe(self):
         for retired in ('cnb-buildkit-image.yml', 'cnb-noble-buildpacks.yml', 'cnb-package.yml', 'cnb-smoke.yml'):
             self.assertFalse((ROOT / '.github/workflows' / retired).exists())
 
+    def test_download_verified_falls_back_to_maven_mirror_on_429(self):
+        import io
+        import urllib.error
+
+        payload = b'spring-cloud-bindings-jar-bytes'
+        sha = _sha(payload)
+        seen = []
+
+        class _FakeResp(io.BytesIO):
+            def __enter__(self):
+                return self
+
+            def __exit__(self, *args):
+                self.close()
+
+        def fake_open(req, timeout):
+            seen.append(req.full_url)
+            if 'repo1.maven.org' in req.full_url:
+                raise urllib.error.HTTPError(req.full_url, 429, 'Too Many Requests', {'Retry-After': '5'}, None)
+            return _FakeResp(payload)
+
+        with tempfile.TemporaryDirectory() as tmp:
+            dest = Path(tmp) / 'artifact.jar'
+            with mock.patch.object(pipeline.inventory, '_safe_open', side_effect=fake_open), \
+                 mock.patch.object(pipeline.time, 'sleep'):
+                got = pipeline._download_verified(
+                    'https://repo1.maven.org/maven2/org/springframework/cloud/spring-cloud-bindings/2.1.0/spring-cloud-bindings-2.1.0.jar',
+                    f'sha256:{sha}',
+                    sha,
+                    dest,
+                )
+            self.assertEqual(got, sha)
+            self.assertEqual(dest.read_bytes(), payload)
+            self.assertEqual(len(seen), 2)
+            self.assertTrue(seen[1].startswith('https://maven.aliyun.com/repository/central/'))
+
 
 if __name__ == '__main__':
     unittest.main()
```

---

### Incident Patch 3: `42de8c59` (2026-12-11)
**Commit Message**: fix(cnb): preserve host:port when extracting repository name (#2846)

Signed-off-by: 张启航 <[REDACTED_EMAIL]>
Co-authored-by: 张启航 <[REDACTED_EMAIL]>

**File**: `hack/cnb-release/pipeline.py` (modified, +10/-2)
```diff
@@ -255,10 +255,18 @@ def pin_image(reference: str, required_arches=('amd64', 'arm64')) -> str:
     return pinned
 
 
+def _repo_of(reference: str) -> str:
+    """Return repository name without :tag or @digest, preserving registry host:port."""
+    name = reference.split('@', 1)[0]
+    last_slash = name.rfind('/')
+    colon = name.rfind(':')
+    return name[:colon] if colon > last_slash else name
+
+
 def platform_child(reference: str, arch: str) -> str:
     digest = run_cmd(['crane', 'digest', '--platform', 'linux/' + arch, reference])
     require(DIGEST_RE.fullmatch(digest), f'invalid platform digest for {reference} ({arch}): {digest}')
-    repo = reference.split('@')[0].rsplit(':', 1)[0]
+    repo = _repo_of(reference)
     child = f'{repo}@{digest}'
     cfg = json.loads(run_cmd(['crane', 'config', child]))
     require(cfg.get('os') == 'linux' and cfg.get('architecture') == arch,
@@ -708,7 +716,7 @@ def _label_single_child(source_child: str, target_tag: str, cap_value: dict, lay
     require(manifest_digest == source_child.rsplit('@', 1)[1], 'child manifest digest mismatch')
     manifest_doc = json.loads(manifest_bytes)
     cfg_desc = manifest_doc['config']
-    repo = source_child.split('@')[0].rsplit(':', 1)[0]
+    repo = _repo_of(source_child)
     cfg_bytes = run_cmd(['crane', 'blob', f'{repo}@{cfg_desc["digest"]}'], raw=True)
     require('sha256:' + sha256_bytes(cfg_bytes) == cfg_desc['digest'], 'child config digest mismatch')
     (blobs / manifest_digest[7:]).write_bytes(manifest_bytes)
```

**File**: `hack/cnb-release/pipeline_test.py` (modified, +14/-0)
```diff
@@ -121,6 +121,20 @@ def _sample_manifest(self, lock, mode='production', run_id='12345'):
             'console_generated_files': {},
         }
 
+    def test_repo_of_preserves_host_port(self):
+        self.assertEqual(
+            pipeline._repo_of('127.0.0.1:45713/rainbond/ubuntu-noble-builder@sha256:' + 'a' * 64),
+            '127.0.0.1:45713/rainbond/ubuntu-noble-builder',
+        )
+        self.assertEqual(
+            pipeline._repo_of('127.0.0.1:45713/rainbond/ubuntu-noble-builder:unlabeled-amd64@sha256:' + 'a' * 64),
+            '127.0.0.1:45713/rainbond/ubuntu-noble-builder',
+        )
+        self.assertEqual(
+            pipeline._repo_of('registry.cn-hangzhou.aliyuncs.com/goodrain/ubuntu-noble-builder:0.0.238@sha256:' + 'b' * 64),
+            'registry.cn-hangzhou.aliyuncs.com/goodrain/ubuntu-noble-builder',
+        )
+
     def test_target_tags_isolate_test_from_production(self):
         lock = self._sample_lock()
         test_tags = pipeline.compute_target_tags(lock, 'test', '99999')
```

#### Recent Merged Pull Requests:
- **PR #2850** (2026-12-11): fix(cnb): throttle concurrent WAN tosutil uploads and retry timeouts (@ZhangSetSail)
- **PR #2849** (2026-12-11): fix(cnb): harden Maven 429 fallback and retry Aliyun ACR login (@ZhangSetSail)
- **PR #2848** (2026-12-11): perf(cnb): use server-side TOS copy and 16 workers for SDK sync (@ZhangSetSail)
- **PR #2847** (2026-12-11): perf(cnb): parallelize crane copy (-j 16) for fast Aliyun ACR push (@ZhangSetSail)
- **PR #2846** (2026-12-11): fix(cnb): preserve host:port when extracting repository name (@ZhangSetSail)
- **PR #2845** (2026-12-11): fix(cnb): create metadata export dir before crane export (@ZhangSetSail)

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

## X. cnb): throttle concurrent WAN tosutil uploads and retry timeouts

**RULE**:
When implementing operations in `hack/cnb-release/pipeline.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in goodrain/rainbond. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `664d507a`: cnb): throttle concurrent WAN tosutil uploads and retry timeouts. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `hack/cnb-release/pipeline.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
_TOS_UPLOAD_SEMAPHORE = threading.Semaphore(4)


    local_upload = not src.startswith('tos://')
    if local_upload:
        cmd.append('-p=8')
    timeout = 1800 if local_upload else 600
            if local_upload:
                with _TOS_UPLOAD_SEMAPHORE:
                    run_cmd(cmd, timeout=timeout)
            else:
                run_cmd(cmd, timeout=timeout)
        except (RuntimeError, subprocess.TimeoutExpired) as err:
                delay = 5 * attempt
                print(f'[tos-cp] retry {attempt}/{retries} for {dst} ({err}); sleeping {delay}s')
                time.sleep(delay)
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
    if not src.startswith('tos://'):
        cmd.append('-p=4')
            run_cmd(cmd, timeout=900)
        except RuntimeError as err:
                time.sleep(2 * attempt)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `664d507a` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
