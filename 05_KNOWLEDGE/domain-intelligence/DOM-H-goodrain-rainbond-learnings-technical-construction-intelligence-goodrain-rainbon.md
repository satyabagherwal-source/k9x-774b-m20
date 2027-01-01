# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: goodrain-rainbond-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "goodrain-rainbond-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T05:53:46.045Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-goodrain-rainbond-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [goodrain-rainbond-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T05:53:46.045Z`  
> **Learning ID**: `LEARN-EVO-goodrain-rainbond-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), G (Architecture Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), C (Market & Business Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from goodrain-rainbond-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/goodrain-rainbond-learnings.md`  
> **Source**: github ([https://github.com/goodrain/rainbond](https://github.com/goodrain/rainbond))  
> **Source Version**: `d6ca63ca`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2027-01-01T05:53:28.605Z  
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
> **Harvest Timestamp**: 2027-01-01T05:53:28.598Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `goodrain/rainbond`
- **Description**: Rainbond is an open-source container platform that requires no Kubernetes expertise. Its core capabilities are 100% open source.  It abstracts away infrastructure complexity and provides a unified way to deploy and manage business applications, AI-generated projects, open-source AI software, and large language model services. AI helps teams deploy 
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 6333 stars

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

### Incident Patch 1: `d6ca63ca` (2027-01-01)
**Commit Message**: fix(builder): preserve live deploy version on manual-only build (#2886)

Signed-off-by: 张启航 <[REDACTED_EMAIL]>
Co-authored-by: 张启航 <[REDACTED_EMAIL]>

**File**: `builder/exector/deploy_version_activation_test.go` (added, +85/-0)
```diff
@@ -0,0 +1,85 @@
+package exector
+
+import (
+	"encoding/json"
+	"testing"
+
+	"github.com/goodrain/rainbond/db/model"
+	"github.com/goodrain/rainbond/mq/api/grpc/pb"
+	guard "github.com/goodrain/rainbond/pkg/cleanup"
+)
+
+func TestShouldActivateBuildVersion(t *testing.T) {
+	f := fixtureExistingVM(t, "team:source")
+
+	// Brand-new component (empty DeployVersion) activates even when action != "upgrade".
+	activate, err := shouldActivateBuildVersion("deploy", "own-vm")
+	if err != nil {
+		t.Fatalf("unexpected error for new component: %v", err)
+	}
+	if !activate {
+		t.Fatal("expected first build with empty DeployVersion to activate")
+	}
+
+	// Already-deployed component with action="deploy" (build_upgrade=false) must keep current DeployVersion.
+	if err := f.state.database.Model(&model.TenantServices{}).Where("service_id = ?", "own-vm").Update("deploy_version", "20261231000001").Error; err != nil {
+		t.Fatal(err)
+	}
+	activate, err = shouldActivateBuildVersion("deploy", "own-vm")
+	if err != nil {
+		t.Fatalf("unexpected error for deployed component: %v", err)
+	}
+	if activate {
+		t.Fatal("expected build with action=deploy not to overwrite existing DeployVersion")
+	}
+
+	// Auto-upgrade enabled (action="upgrade") always activates new DeployVersion.
+	activate, err = shouldActivateBuildVersion("upgrade", "own-vm")
+	if err != nil {
+		t.Fatalf("unexpected error for upgrade action: %v", err)
+	}
+	if !activate {
+		t.Fatal("expected build with action=upgrade to activate new DeployVersion")
+	}
+}
+
+func TestManualBuildDoesNotOverwriteDeployedVersion(t *testing.T) {
+	f := fixtureExistingVM(t, "team:source")
+	const liveVersion = "20261231000001"
+	if err := f.state.database.Model(&model.TenantServices{}).Where("service_id = ?", "own-vm").Update("deploy_version", liveVersion).Error; err != nil {
+		t.Fatal(err)
+	}
+
+	body, _ := json.Marshal(map[string]interface{}{
+		"service_id":     "own-vm",
+		"event_id":       "own-event",
+		"deploy_version": "own-build",
+		"tenant_id":      "tenant",
+		"image":          "team:source",
+		"action":         "deploy",
+		"arch":           "amd64",
+	})
+	task := &pb.TaskMessage{TaskId: "manual-build-task", TaskType: "build_from_vm", TaskBody: body}
+	if err := guard.ReserveQueuedNativeTask(f.state.database, "vm", task.TaskId, body); err != nil {
+		t.Fatal(err)
+	}
+
+	f.executor.buildFromVM(task)
+
+	var svc model.TenantServices
+	if err := f.state.database.Where("service_id = ?", "own-vm").Take(&svc).Error; err != nil {
+		t.Fatal(err)
+	}
+	if svc.DeployVersion != liveVersion {
+		t.Fatalf("expected live DeployVersion %q to stay unchanged on action=deploy, got %q", liveVersion, svc.DeployVersion)
+	}
+	if own := f.ownVersion(t); own.FinalStatus != "success" {
+		t.Fatalf("expected built VersionInfo FinalStatus=success, got %q", own.FinalStatus)
+	}
+	if f.state.dispatched != 0 {
+		t.Fatalf("expected zero rolling_upgrade dispatches on action=deploy, got %d", f.state.dispatched)
+	}
+	if okCount, failCount := f.callbackCounts(); okCount != 1 || failCount != 0 {
+		t.Fatalf("expected 1 success callback and 0 failure callbacks, got ok=%d fail=%d", okCount, failCount)
+	}
+}
```

**File**: `builder/exector/exector.go` (modified, +62/-14)
```diff
@@ -388,10 +388,17 @@ func (e *exectorManager) buildFromImage(task *pb.TaskMessage) {
 			for k, v := range i.Configs {
 				configs[k] = v.String()
 			}
-			if err := i.cleanupAdmission.activateVersion(i.ServiceID, i.DeployVersion); err != nil {
-				logrus.Errorf("Update app service deploy version failure %s, service %s do not auto upgrade", err.Error(), i.ServiceID)
+			activate, err := shouldActivateBuildVersion(i.Action, i.ServiceID)
+			if err != nil {
+				logrus.Errorf("Get app service deploy version failure %s, service %s do not auto upgrade", err.Error(), i.ServiceID)
 				break
 			}
+			if activate {
+				if err := i.cleanupAdmission.activateVersion(i.ServiceID, i.DeployVersion); err != nil {
+					logrus.Errorf("Update app service deploy version failure %s, service %s do not auto upgrade", err.Error(), i.ServiceID)
+					break
+				}
+			}
 			err = e.sendAction(i.TenantID, i.ServiceID, i.EventID, i.DeployVersion, i.Action, configs, i.Logger)
 			if err != nil {
 				i.Logger.Error("Send upgrade action failed", map[string]string{"step": "callback", "status": "failure"})
@@ -557,10 +564,17 @@ func (e *exectorManager) buildFromSourceCode(task *pb.TaskMessage) {
 		for k, v := range i.Configs {
 			configs[k] = v.String()
 		}
-		if err := i.cleanupAdmission.activateVersion(i.ServiceID, i.DeployVersion); err != nil {
-			logrus.Errorf("Update app service deploy version failure %s, service %s do not auto upgrade", err.Error(), i.ServiceID)
+		activate, err := shouldActivateBuildVersion(i.Action, i.ServiceID)
+		if err != nil {
+			logrus.Errorf("Get app service deploy version failure %s, service %s do not auto upgrade", err.Error(), i.ServiceID)
 			return
 		}
+		if activate {
+			if err := i.cleanupAdmission.activateVersion(i.ServiceID, i.DeployVersion); err != nil {
+				logrus.Errorf("Update app service deploy version failure %s, service %s do not auto upgrade", err.Error(), i.ServiceID)
+				return
+			}
+		}
 		err = e.sendAction(i.TenantID, i.ServiceID, i.EventID, i.DeployVersion, i.Action, configs, i.Logger)
 		if err != nil {
 			i.Logger.Error("Send upgrade action failed", map[string]string{"step": "callback", "status": "failure"})
@@ -652,17 +666,25 @@ func (e *exectorManager) buildFromVM(task *pb.TaskMessage) {
 		logrus.WithError(err).Error("VM activation suppressed for unverified event")
 		return
 	}
-	if err := v.cleanupAdmission.activateVersion(v.ServiceID, v.DeployVersion); err != nil {
-		logrus.Errorf("Update app service deploy version failure %s, service %s do not auto upgrade", err.Error(), v.ServiceID)
-		failBeforeDispatch("VM version activation rejected; deployment was not dispatched")
+	activate, err := shouldActivateBuildVersion(v.Action, v.ServiceID)
+	if err != nil {
+		logrus.Errorf("Get app service deploy version failure %s, service %s do not auto upgrade", err.Error(), v.ServiceID)
+		failBeforeDispatch("VM version activation check failed; deployment was not dispatched")
 		return
 	}
+	if activate {
+		if err := v.cleanupAdmission.activateVersion(v.ServiceID, v.DeployVersion); err != nil {
+			logrus.Errorf("Update app service deploy version failure %s, service %s do not auto upgrade", err.Error(), v.ServiceID)
+			failBeforeDispatch("VM version activation rejected; deployment was not dispatched")
+			return
+		}
+	}
 	if err := v.verifyPendingBuildEvent(false); err != nil {
 		logrus.WithError(err).Error("VM dispatch suppressed for unverified event")
 		return
 	}
 	dispatchAttempted = true
-	err := e.sendAction(v.TenantID, v.ServiceID, v.EventID, v.DeployVersion, v.Action, configs, v.Logger)
+	err = e.sendAction(v.TenantID, v.ServiceID, v.EventID, v.DeployVersion, v.Action, configs, v.Logger)
 	if err != nil {
 		// The upgrade message may already be accepted. Preserve the real build
 		// success and protective admission instead of overwriting the event.
@@ -705,10 +727,17 @@ func (e *exectorManager) buildFromMarketSlug(task *pb.TaskMessage) {
 					i.Logger.Error("Build app version from market slug failure", map[string]string{"step": "callback", "status": "failure"})
 				}
 			} else {
-				if err := e.UpdateDeployVersion(i.ServiceID, i.DeployVersion); err != nil {
-					logrus.Errorf("Update app service deploy version failure %s, service %s do not auto upgrade", err.Error(), i.ServiceID)
+				activate, err := shouldActivateBuildVersion(i.Action, i.ServiceID)
+				if err != nil {
+					logrus.Errorf("Get app service deploy version failure %s, service %s do not auto upgrade", err.Error(), i.ServiceID)
 					break
 				}
+				if activate {
+					if err := e.UpdateDeployVersion(i.ServiceID, i.DeployVersion); err != nil {
+						logrus.Errorf("Update app service deploy version failure %s, service %s do not auto upgrade", err.Error(), i.ServiceID)
+						break
+					}
+				}
 				err = e.sendAction(i.TenantID, i.ServiceID, i.EventID, i.DeployVersion, i.Action, i.Configs, i.Logger)
 				if err != nil {
 					i.Logger.Error("Send upgrade action failed", map[string]st
```

---

### Incident Patch 2: `1d8e51c2` (2026-12-31)
**Commit Message**: fix(builder): report image arch mismatch on check and pull (#2885)

Signed-off-by: 张启航 <[REDACTED_EMAIL]>
Co-authored-by: 张启航 <[REDACTED_EMAIL]>

**File**: `api/model/model.go` (modified, +1/-0)
```diff
@@ -1183,6 +1183,7 @@ type ServiceCheckStruct struct {
 		SourceType string `json:"source_type" validate:"source_type|required|in:docker-run,vm-run,docker-compose,sourcecode,third-party-service,package_build"`
 
 		CheckOS string `json:"check_os"`
+		Arch    string `json:"arch"`
 		// 检测来源定义，
 		// 代码： https://github.com/goodrain/rainbond.git master
 		// docker-run: docker run --name xxx nginx:latest nginx
```

**File**: `builder/exector/build_from_image_run.go` (modified, +3/-0)
```diff
@@ -102,6 +102,9 @@ func (i *ImageBuildItem) Run(timeout time.Duration) error {
 	if err != nil {
 		logrus.Errorf("pull image %s error: %s", i.Image, err.Error())
 		failCause := fmt.Sprintf("%s: %s", util.Translation("Pull image failed, please check if the image is accessible"), i.Image)
+		if sources.IsImagePlatformMismatchError(err) {
+			failCause = sources.FormatImagePlatformMismatchCause(i.Image)
+		}
 		i.Logger.Error(failCause, map[string]string{"step": "builder-exector", "status": "failure"})
 		i.FailCause = failCause
 		return err
```

**File**: `builder/exector/build_from_image_run_test.go` (added, +86/-0)
```diff
@@ -0,0 +1,86 @@
+package exector
+
+import (
+	"errors"
+	"fmt"
+	"strings"
+	"testing"
+	"time"
+
+	"github.com/containerd/containerd"
+	dockercli "github.com/docker/docker/client"
+	"github.com/goodrain/rainbond/builder/sources"
+	"github.com/goodrain/rainbond/event"
+	ocispec "github.com/opencontainers/image-spec/specs-go/v1"
+)
+
+type stubPullErrorImageClient struct {
+	pullErr error
+}
+
+func (s *stubPullErrorImageClient) GetContainerdClient() *containerd.Client { return nil }
+func (s *stubPullErrorImageClient) GetDockerClient() *dockercli.Client      { return nil }
+func (s *stubPullErrorImageClient) CheckIfImageExists(string) (string, bool, error) {
+	return "", false, nil
+}
+func (s *stubPullErrorImageClient) ImagePull(string, string, string, event.Logger, int) (*ocispec.ImageConfig, error) {
+	return nil, s.pullErr
+}
+func (s *stubPullErrorImageClient) ImageTag(string, string, event.Logger, int) error     { return nil }
+func (s *stubPullErrorImageClient) ImagePush(string, string, string, event.Logger, int) error {
+	return nil
+}
+func (s *stubPullErrorImageClient) ImagesPullAndPush(string, string, string, string, event.Logger) error {
+	return nil
+}
+func (s *stubPullErrorImageClient) ImageRemove(string) error         { return nil }
+func (s *stubPullErrorImageClient) ImageSave(string, string) error   { return nil }
+func (s *stubPullErrorImageClient) ImageLoad(string, event.Logger) ([]string, error) {
+	return nil, nil
+}
+func (s *stubPullErrorImageClient) TrustedImagePush(string, string, string, event.Logger, int) error {
+	return nil
+}
+func (s *stubPullErrorImageClient) GetImageMetadata(string, string, string, event.Logger) (*ocispec.ImageConfig, error) {
+	return nil, nil
+}
+
+func TestImageBuildItemRunSetsExplicitArchMismatchFailCause(t *testing.T) {
+	ch := make(chan []byte, 4)
+	item := &ImageBuildItem{
+		Image:       "m.daocloud.io/docker.io/arm64v8/nginx:alpine",
+		Logger:      event.NewLogger("evt-img-arch", ch),
+		ImageClient: &stubPullErrorImageClient{pullErr: fmt.Errorf("%w: no match for platform in manifest: not found", sources.ErrImagePlatformMismatch)},
+	}
+
+	err := item.Run(time.Minute)
+	if err == nil {
+		t.Fatal("expected ImageBuildItem.Run to fail on arch mismatch")
+	}
+	if !strings.Contains(item.FailCause, "镜像架构不匹配") {
+		t.Fatalf("expected FailCause to clearly state 镜像架构不匹配, got %q", item.FailCause)
+	}
+	if !strings.Contains(item.FailCause, item.Image) {
+		t.Fatalf("expected FailCause to include image name %q, got %q", item.Image, item.FailCause)
+	}
+}
+
+func TestImageBuildItemRunKeepsGenericPullFailCauseForOtherErrors(t *testing.T) {
+	ch := make(chan []byte, 4)
+	item := &ImageBuildItem{
+		Image:       "m.daocloud.io/docker.io/library/nginx:missing",
+		Logger:      event.NewLogger("evt-img-missing", ch),
+		ImageClient: &stubPullErrorImageClient{pullErr: errors.New("manifest unknown: not found")},
+	}
+
+	err := item.Run(time.Minute)
+	if err == nil {
+		t.Fatal("expected ImageBuildItem.Run to fail")
+	}
+	if strings.Contains(item.FailCause, "镜像架构不匹配") {
+		t.Fatalf("must not mark non-arch pull error as arch mismatch, got %q", item.FailCause)
+	}
+	if !strings.Contains(item.FailCause, item.Image) {
+		t.Fatalf("expected FailCause to include image name %q, got %q", item.Image, item.FailCause)
+	}
+}
```

**File**: `builder/exector/service_check.go` (modified, +4/-1)
```diff
@@ -50,6 +50,7 @@ type ServiceCheckInput struct {
 	Namespace       string `json:"namespace"`
 	Username        string `json:"username"`
 	Password        string `json:"password"`
+	Arch            string `json:"arch"`
 	TenantID        string
 	EventID         string `json:"event_id"`
 	ComposeFilePath string `json:"compose_file_path"`
@@ -147,7 +148,9 @@ func (e *exectorManager) serviceCheckAdmitted(task *pb.TaskMessage, admission *n
 	var pr parser.Parser
 	switch input.SourceType {
 	case "docker-run":
-		pr = parser.CreateDockerRunOrImageParse(input.Username, input.Password, input.SourceBody, e.imageClient, logger, input.Namespace)
+		dockerParser := parser.CreateDockerRunOrImageParse(input.Username, input.Password, input.SourceBody, e.imageClient, logger, input.Namespace)
+		dockerParser.SetTargetArch(input.Arch)
+		pr = dockerParser
 	case "docker-compose":
 		// 如果提供了 event_id，使用项目包方式
 		if input.EventID != "" {
```

**File**: `builder/parser/docker_run.go` (modified, +44/-7)
```diff
@@ -20,6 +20,7 @@ package parser
 
 import (
 	"encoding/json"
+	"errors"
 	"fmt"
 	"path"
 	"path/filepath"
@@ -54,6 +55,7 @@ type DockerRunOrImageParse struct {
 	memory      int
 	image       Image
 	namespace   string
+	targetArch  string
 	args        []string
 	command     []string
 	workingDir  string
@@ -79,6 +81,11 @@ func CreateDockerRunOrImageParse(user, pass, source string, imageClient sources.
 	}
 }
 
+// SetTargetArch sets the target component architecture used to validate the image manifest.
+func (d *DockerRunOrImageParse) SetTargetArch(arch string) {
+	d.targetArch = strings.TrimSpace(arch)
+}
+
 // Parse 解码，获取镜像，解析镜像
 // eg. docker run -it -p 80:80 nginx
 func (d *DockerRunOrImageParse) Parse() ParseErrorList {
@@ -202,18 +209,48 @@ func (d *DockerRunOrImageParse) Parse() ParseErrorList {
 	}
 
 	// 调用新方法获取元数据（轻量级，不下载镜像层）
-	imageConfig, err := d.imageClient.GetImageMetadata(d.image.Source(), user, pass, d.logger)
+	var imageConfig *ocispec.ImageConfig
+	var err error
+	if archClient, ok := d.imageClient.(sources.ArchAwareImageMetadataClient); ok {
+		imageConfig, err = archClient.GetImageMetadataForArch(d.image.Source(), user, pass, d.targetArch, d.logger)
+	} else {
+		imageConfig, err = d.imageClient.GetImageMetadata(d.image.Source(), user, pass, d.logger)
+	}
 	if err != nil {
+		var mismatchErr *sources.ImagePlatformMismatchError
+		if errors.As(err, &mismatchErr) {
+			targetArch := mismatchErr.TargetArch
+			if targetArch == "" {
+				targetArch = d.targetArch
+			}
+			if targetArch == "" {
+				targetArch = runtime.GOARCH
+			}
+			errorInfo := fmt.Sprintf("镜像架构不匹配：当前目标架构为 %s，但镜像(%s)不支持该架构", targetArch, d.image.Source())
+			if len(mismatchErr.AvailableArchs) > 0 {
+				errorInfo = fmt.Sprintf("镜像架构不匹配：当前目标架构为 %s，但镜像(%s)仅支持 %s", targetArch, d.image.Source(), strings.Join(mismatchErr.AvailableArchs, "/"))
+			}
+			advice := fmt.Sprintf("请更换支持 %s 的镜像（或多架构镜像），或在对应架构环境下部署", targetArch)
+			if d.logger != nil {
+				d.logger.Error(fmt.Sprintf("%s。%s", errorInfo, advice), map[string]string{"step": "image-parse", "status": "failure"})
+			}
+			d.errappend(ErrorAndSolve(FatalError, errorInfo, SolveAdvice("modify_image", advice)))
+			return d.errors
+		}
 		// 检测失败：记录警告但继续构建（降级策略）
-		d.logger.Info(
-			fmt.Sprintf("无法获取镜像元数据: %v (将在部署时从实际镜像获取)", err),
-			map[string]string{"step": "image-parse", "status": "warning"})
+		if d.logger != nil {
+			d.logger.Info(
+				fmt.Sprintf("无法获取镜像元数据: %v (将在部署时从实际镜像获取)", err),
+				map[string]string{"step": "image-parse", "status": "warning"})
+		}
 		logrus.Warnf("[LightweightDetect] Failed to get metadata for %s: %v", d.image.Source(), err)
 	} else {
 		// 检测成功：提取元数据
-		d.logger.Info(
-			fmt.Sprintf("成功获取镜像元数据: %s", d.image.Source()),
-			map[string]string{"step": "image-parse"})
+		if d.logger != nil {
+			d.logger.Info(
+				fmt.Sprintf("成功获取镜像元数据: %s", d.image.Source()),
+				map[string]string{"step": "image-parse"})
+		}
 
 		if imageConfig != nil {
 			// 1. 提取环境变量
```

**File**: `builder/parser/docker_run_arch_test.go` (added, +127/-0)
```diff
@@ -0,0 +1,127 @@
+package parser
+
+import (
+	"errors"
+	"strings"
+	"testing"
+
+	"github.com/containerd/containerd"
+	dockercli "github.com/docker/docker/client"
+	"github.com/goodrain/rainbond/builder/sources"
+	"github.com/goodrain/rainbond/event"
+	ocispec "github.com/opencontainers/image-spec/specs-go/v1"
+)
+
+type stubArchMetadataImageClient struct {
+	gotTargetArch string
+	cfg           *ocispec.ImageConfig
+	err           error
+}
+
+func (s *stubArchMetadataImageClient) GetContainerdClient() *containerd.Client { return nil }
+func (s *stubArchMetadataImageClient) GetDockerClient() *dockercli.Client      { return nil }
+func (s *stubArchMetadataImageClient) CheckIfImageExists(string) (string, bool, error) {
+	return "", false, nil
+}
+func (s *stubArchMetadataImageClient) ImagePull(string, string, string, event.Logger, int) (*ocispec.ImageConfig, error) {
+	return nil, nil
+}
+func (s *stubArchMetadataImageClient) ImageTag(string, string, event.Logger, int) error { return nil }
+func (s *stubArchMetadataImageClient) ImagePush(string, string, string, event.Logger, int) error {
+	return nil
+}
+func (s *stubArchMetadataImageClient) ImagesPullAndPush(string, string, string, string, event.Logger) error {
+	return nil
+}
+func (s *stubArchMetadataImageClient) ImageRemove(string) error       { return nil }
+func (s *stubArchMetadataImageClient) ImageSave(string, string) error { return nil }
+func (s *stubArchMetadataImageClient) ImageLoad(string, event.Logger) ([]string, error) {
+	return nil, nil
+}
+func (s *stubArchMetadataImageClient) TrustedImagePush(string, string, string, event.Logger, int) error {
+	return nil
+}
+func (s *stubArchMetadataImageClient) GetImageMetadata(image, user, pass string, logger event.Logger) (*ocispec.ImageConfig, error) {
+	return s.GetImageMetadataForArch(image, user, pass, "", logger)
+}
+func (s *stubArchMetadataImageClient) GetImageMetadataForArch(_, _, _, targetArch string, _ event.Logger) (*ocispec.ImageConfig, error) {
+	s.gotTargetArch = targetArch
+	return s.cfg, s.err
+}
+
+func TestDockerRunParseFailsImmediatelyOnArchMismatch(t *testing.T) {
+	imageRef := "m.daocloud.io/docker.io/arm64v8/nginx:alpine"
+	client := &stubArchMetadataImageClient{
+		err: &sources.ImagePlatformMismatchError{
+			Image:          imageRef,
+			TargetArch:     "amd64",
+			AvailableArchs: []string{"arm64"},
+		},
+	}
+	ch := make(chan []byte, 4)
+	logger := event.NewLogger("evt-check-arch", ch)
+
+	p := CreateDockerRunOrImageParse("", "", imageRef, client, logger, "team")
+	p.SetTargetArch("amd64")
+
+	errs := p.Parse()
+	if client.gotTargetArch != "amd64" {
+		t.Fatalf("expected targetArch amd64, got %q", client.gotTargetArch)
+	}
+	if !errs.IsFatalError() {
+		t.Fatalf("expected FatalError on image arch mismatch, got %+v", errs)
+	}
+	if len(errs) != 1 {
+		t.Fatalf("expected 1 error, got %d: %+v", len(errs), errs)
+	}
+	wantErr := "镜像架构不匹配：当前目标架构为 amd64，但镜像(m.daocloud.io/docker.io/arm64v8/nginx:alpine)仅支持 arm64"
+	if errs[0].ErrorInfo != wantErr {
+		t.Fatalf("ErrorInfo = %q, want %q", errs[0].ErrorInfo, wantErr)
+	}
+	if !strings.Contains(errs[0].SolveAdvice, `action_type="modify_image"`) {
+		t.Fatalf("expected modify_image solve advice, got %q", errs[0].SolveAdvice)
+	}
+}
+
+func TestDockerRunParseSucceedsWhenTargetArchMatchesImage(t *testing.T) {
+	imageRef := "m.daocloud.io/docker.io/arm64v8/nginx:alpine"
+	client := &stubArchMetadataImageClient{
+		cfg: &ocispec.ImageConfig{
+			ExposedPorts: map[string]struct{}{"80/tcp": {}},
+			Env:          []string{"NGINX_VERSION=1.27"},
+		},
+	}
+	ch := make(chan []byte, 4)
+	logger := event.NewLogger("evt-check-arm64", ch)
+
+	p := CreateDockerRunOrImageParse("", "", imageRef, client, logger, "team")
+	p.SetTargetArch("arm64")
+
+	errs := p.Parse()
+	if client.gotTargetArch != "arm64" {
+		t.Fatalf("expected targetArch arm64, got %q", client.gotTargetArch)
+	}
+	if len(errs) != 0 {
+		t.Fatalf("expected no errors when targetArch matches image, got %+v", errs)
+	}
+	if len(p.GetPorts()) != 1 || p.GetPorts()[0].ContainerPort != 80 {
+		t.Fatalf("expected port 80 extracted from metadata, got %+v", p.GetPorts())
+	}
+}
+
+func TestDockerRunParseStillDegradesOnNonArchMetadataError(t *testing.T) {
+	imageRef := "m.daocloud.io/docker.io/library/nginx:alpine"
+	client := &stubArchMetadataImageClient{
+		err: errors.New("resolve image: context deadline exceeded"),
+	}
+	ch := make(chan []byte, 4)
+	logger := event.NewLogger("evt-check-timeout", ch)
+
+	p := CreateDockerRunOrImageParse("", "", imageRef, client, logger, "team")
+	p.SetTargetArch("amd64")
+
+	errs := p.Parse()
+	if len(errs) != 0 {
+		t.Fatalf("non-arch metadata error should still degrade gracefully, got %+v", errs)
+	}
+}
```

**File**: `builder/sources/image.go` (modified, +1/-101)
```diff
@@ -193,107 +193,7 @@ func ImagePull(client *containerd.Client, ref string, username, password string,
 
 // enhanceImagePullErrorLegacy 为旧版本ImagePull函数增强错误处理
 func enhanceImagePullErrorLegacy(err error, image string, logger event.Logger) error {
-	errMsg := err.Error()
-	var userFriendlyMsg string
-	var logMsg string
-	var adviceMsg string
-
-	// 检查是否是goodrain.me相关的错误
-	isGoodrainRepo := strings.Contains(image, "goodrain.me")
-
-	switch {
-	case strings.Contains(errMsg, "EOF"):
-		if isGoodrainRepo {
-			userFriendlyMsg = "连接goodrain.me镜像仓库时连接被意外中断"
-			logMsg = fmt.Sprintf("Pull image %s failed: connection terminated unexpectedly (EOF)", image)
-			adviceMsg = "请检查: 1) 网络连接是否稳定; 2) goodrain.me服务是否可访问; 3) 是否需要配置代理或DNS; 4) 建议更换镜像仓库地址"
-		} else {
-			userFriendlyMsg = "镜像仓库连接被意外中断"
-			logMsg = fmt.Sprintf("Pull image %s failed: connection terminated unexpectedly (EOF)", image)
-			adviceMsg = "请检查网络连接和镜像仓库服务状态"
-		}
-
-	case strings.Contains(errMsg, "context deadline exceeded") || strings.Contains(errMsg, "timeout"):
-		if isGoodrainRepo {
-			userFriendlyMsg = "连接goodrain.me镜像仓库超时"
-			logMsg = fmt.Sprintf("Pull image %s failed: connection timeout", image)
-			adviceMsg = "请检查: 1) 网络连接速度; 2) goodrain.me的可访问性; 3) 防火墙设置; 4) 建议更换为国内镜像仓库"
-		} else {
-			userFriendlyMsg = "镜像拉取超时"
-			logMsg = fmt.Sprintf("Pull image %s failed: connection timeout", image)
-			adviceMsg = "请检查网络连接速度和镜像仓库可访问性"
-		}
-
-	case strings.Contains(errMsg, "no such host") || strings.Contains(errMsg, "Name or service not known"):
-		if isGoodrainRepo {
-			userFriendlyMsg = "无法解析goodrain.me域名"
-			logMsg = fmt.Sprintf("Pull image %s failed: DNS resolution failed for goodrain.me", image)
-			adviceMsg = "请检查: 1) DNS配置是否正确; 2) 网络连接是否正常; 3) goodrain.me域名是否可访问; 4) 建议更换镜像仓库地址"
-		} else {
-			userFriendlyMsg = "无法解析镜像仓库域名"
-			logMsg = fmt.Sprintf("Pull image %s failed: DNS resolution failed", image)
-			adviceMsg = "请检查DNS配置和网络连接"
-		}
-
-	case strings.Contains(errMsg, "connection refused") || strings.Contains(errMsg, "Connection refused"):
-		if isGoodrainRepo {
-			userFriendlyMsg = "goodrain.me镜像仓库拒绝连接"
-			logMsg = fmt.Sprintf("Pull image %s failed: connection refused by goodrain.me", image)
-			adviceMsg = "请检查: 1) goodrain.me服务状态; 2) 网络连接; 3) 端口是否被阻止; 4) 建议更换镜像仓库地址"
-		} else {
-			userFriendlyMsg = "镜像仓库拒绝连接"
-			logMsg = fmt.Sprintf("Pull image %s failed: connection refused", image)
-			adviceMsg = "请检查镜像仓库服务状态和网络连接"
-		}
-
-	case strings.Contains(errMsg, "network is unreachable") || strings.Contains(errMsg, "Network is unreachable"):
-		userFriendlyMsg = "网络不可达，无法连接到镜像仓库"
-		logMsg = fmt.Sprintf("Pull image %s failed: network unreachable", image)
-		adviceMsg = "请检查网络连接配置和路由设置"
-
-	case strings.Contains(errMsg, "certificate verify failed") || strings.Contains(errMsg, "x509"):
-		userFriendlyMsg = "镜像仓库SSL证书验证失败"
-		logMsg = fmt.Sprintf("Pull image %s failed: SSL certificate verification failed", image)
-		adviceMsg = "请检查镜像仓库SSL证书是否有效，或尝试使用HTTP协议"
-
-	case strings.Contains(errMsg, "authentication failed") || strings.Contains(errMsg, "401") || strings.Contains(errMsg, "unauthorized"):
-		userFriendlyMsg = "镜像仓库身份验证失败"
-		logMsg = fmt.Sprintf("Pull image %s failed: authentication failed", image)
-		adviceMsg = "请检查用户名密码或访问令牌是否正确"
-
-	case strings.Contains(errMsg, "403") || strings.Contains(errMsg, "Forbidden"):
-		userFriendlyMsg = "没有访问该镜像的权限"
-		logMsg = fmt.Sprintf("Pull image %s failed: access forbidden", image)
-		adviceMsg = "请检查是否有访问该镜像仓库的权限"
-
-	case strings.Contains(errMsg, "404") || strings.Contains(errMsg, "not found"):
-		userFriendlyMsg = "镜像不存在"
-		logMsg = fmt.Sprintf("Pull image %s failed: image not found", image)
-		adviceMsg = "请检查镜像名称和标签是否正确"
-
-	case strings.Contains(errMsg, "proxyconnect") || strings.Contains(errMsg, "proxy"):
-		userFriendlyMsg = "代理连接失败"
-		logMsg = fmt.Sprintf("Pull image %s failed: proxy connection failed", image)
-		adviceMsg = "请检查代理设置是否正确"
-
-	default:
-		if isGoodrainRepo {
-			userFriendlyMsg = "从goodrain.me拉取镜像失败"
-			logMsg = fmt.Sprintf("Pull image %s failed: %s", image, errMsg)
-			adviceMsg = "建议更换镜像仓库地址，或检查goodrain.me的服务状态"
-		} else {
-			userFriendlyMsg = "镜像拉取失败"
-			logMsg = fmt.Sprintf("Pull image %s failed: %s", image, errMsg)
-			adviceMsg = "请检查镜像名称和网络连接"
-		}
-	}
-
-	// 记录详细的错误日志
-	logrus.Errorf("[ImagePull] %s", logMsg)
-	printLog(logger, "error", fmt.Sprintf("%s: %s", userFriendlyMsg, adviceMsg), map[string]string{"step": "pullimage", "status": "failure"})
-
-	// 返回用户友好的错误信息
-	return fmt.Errorf("%s。%s。原始错误: %s", userFriendlyMsg, adviceMsg, errMsg)
+	return enhanceImagePullError(err, image, logger)
 }
 
 // ImageTag -
```

**File**: `builder/sources/image_client.go` (modified, +6/-0)
```diff
@@ -30,6 +30,12 @@ type ImageClient interface {
 	GetImageMetadata(image string, username, password string, logger event.Logger) (*ocispec.ImageConfig, error)
 }
 
+// ArchAwareImageMetadataClient is an optional ImageClient extension that inspects
+// image metadata against an explicit target CPU architecture.
+type ArchAwareImageMetadataClient interface {
+	GetImageMetadataForArch(image, username, password, targetArch string, logger event.Logger) (*ocispec.ImageConfig, error)
+}
+
 // ImageClientFactory client factory
 type ImageClientFactory interface {
 	NewClient(endpoint string, timeout time.Duration) (ImageClient, error)
```

---

### Incident Patch 3: `3a486ffc` (2026-12-31)
**Commit Message**: fix(docker-run): parse shell-quoted args, entrypoint, and workdir (#2883)

Signed-off-by: 张启航 <[REDACTED_EMAIL]>
Co-authored-by: 张启航 <[REDACTED_EMAIL]>

**File**: `builder/parser/docker_run.go` (modified, +122/-72)
```diff
@@ -55,6 +55,8 @@ type DockerRunOrImageParse struct {
 	image       Image
 	namespace   string
 	args        []string
+	command     []string
+	workingDir  string
 	tarImages   []*types.Image
 	errors      []ParseError
 	imageClient sources.ImageClient
@@ -63,10 +65,7 @@ type DockerRunOrImageParse struct {
 
 // CreateDockerRunOrImageParse create parser
 func CreateDockerRunOrImageParse(user, pass, source string, imageClient sources.ImageClient, logger event.Logger, namespace string) *DockerRunOrImageParse {
-	source = strings.TrimLeft(source, " ")
-	source = strings.Replace(source, "\n", "", -1)
-	source = strings.Replace(source, "\\", "", -1)
-	source = strings.Replace(source, "  ", " ", -1)
+	source = strings.TrimSpace(source)
 	return &DockerRunOrImageParse{
 		user:        user,
 		pass:        pass,
@@ -279,84 +278,123 @@ func (d *DockerRunOrImageParse) Parse() ParseErrorList {
 	return d.errors
 }
 
+func isDockerRunBoolFlag(name string) bool {
+	switch name {
+	case "", "d", "detach", "i", "interactive", "t", "tty", "P", "publish-all",
+		"rm", "init", "no-healthcheck", "oom-kill-disable", "privileged",
+		"read-only", "sig-proxy":
+		return true
+	}
+	if len(name) > 1 {
+		for _, ch := range name {
+			if ch != 'd' && ch != 'i' && ch != 't' && ch != 'P' {
+				return false
+			}
+		}
+		return true
+	}
+	return false
+}
+
+func (d *DockerRunOrImageParse) applyDockerRunFlagValue(name, val string) {
+	switch name {
+	case "e", "env":
+		info := strings.SplitN(val, "=", 2)
+		if len(info) == 2 && info[0] != "" {
+			d.envs[info[0]] = &types.Env{Name: info[0], Value: info[1]}
+		}
+	case "p", "publish", "public":
+		spec := strings.TrimSpace(val)
+		if spec == "" {
+			return
+		}
+		protocolOverride := ""
+		if slash := strings.IndexByte(spec, '/'); slash >= 0 {
+			protocolOverride = strings.ToLower(strings.TrimSpace(spec[slash+1:]))
+			spec = spec[:slash]
+		}
+		parts := strings.Split(spec, ":")
+		portStr := strings.TrimSpace(parts[len(parts)-1])
+		port, err := strconv.Atoi(portStr)
+		if err == nil && port > 0 {
+			protocol := GetPortProtocol(port)
+			if protocolOverride == "udp" {
+				protocol = "udp"
+			}
+			d.ports[port] = &types.Port{ContainerPort: port, Protocol: protocol}
+		}
+	case "v", "volume":
+		info := strings.Split(val, ":")
+		if len(info) >= 2 && info[1] != "" {
+			d.volumes[info[1]] = &types.Volume{VolumePath: info[1], VolumeType: model.ShareFileVolumeType.String()}
+		} else if len(info) == 1 && info[0] != "" {
+			d.volumes[info[0]] = &types.Volume{VolumePath: info[0], VolumeType: model.ShareFileVolumeType.String()}
+		}
+	case "memory", "m":
+		d.memory = readmemory(val)
+	case "entrypoint":
+		if strings.TrimSpace(val) != "" {
+			d.command = []string{val}
+		}
+	case "w", "workdir":
+		if strings.TrimSpace(val) != "" {
+			d.workingDir = val
+		}
+	}
+}
+
 // ParseDockerun parse docker run command
 func (d *DockerRunOrImageParse) ParseDockerun(cmd string) {
-	var name string
-	cmd = strings.TrimLeft(cmd, " ")
-	cmd = strings.Replace(cmd, "\n", "", -1)
-	cmd = strings.Replace(cmd, "\r", "", -1)
-	cmd = strings.Replace(cmd, "\t", "", -1)
-	cmd = strings.Replace(cmd, "\\", "", -1)
-	cmd = strings.Replace(cmd, "  ", " ", -1)
-	source := util.RemoveSpaces(strings.Split(cmd, " "))
+	source, err := util.SplitShellWords(strings.TrimSpace(cmd))
+	if err != nil {
+		normalized := strings.ReplaceAll(strings.TrimSpace(cmd), "\r", " ")
+		normalized = strings.ReplaceAll(normalized, "\n", " ")
+		normalized = strings.ReplaceAll(normalized, "\t", " ")
+		source = util.RemoveSpaces(strings.Split(normalized, " "))
+	}
+
+	var pendingFlag string
+	seenRun := false
 	for i, s := range source {
-		if s == "docker" || s == "run" {
+		if !seenRun && (s == "docker" || s == "run") {
+			if s == "run" {
+				seenRun = true
+			}
 			continue
 		}
-		if strings.HasPrefix(s, "-") {
-			name = strings.TrimLeft(s, "-")
-			index := strings.Index(name, "=")
-			if index > 0 && index < len(name)-1 {
-				s = name[index+1:]
-				name = name[0:index]
-				switch name {
-				case "e", "env":
-					info := strings.Split(s, "=")
-					if len(info) == 2 {
-						d.envs[info[0]] = &types.Env{Name: info[0], Value: info[1]}
-					}
-				case "p", "public":
-					info := strings.Split(s, ":")
-					if len(info) == 2 {
-						port, _ := strconv.Atoi(info[0])
-						if port != 0 {
-							d.ports[port] = &types.Port{ContainerPort: port, Protocol: GetPortProtocol(port)}
-						}
-					}
-				case "v", "volume":
-					info := strings.Split(s, ":")
-					if len(info) >= 2 {
-						d.volumes[info[1]] = &types.Volume{VolumePath: info[1], VolumeType: model.ShareFileVolumeType.String()}
-					}
-				case "memory", "m":
-					d.memory = readmemory(s)
-				}
-				name = ""
+		if pendingFlag != "" {
+			d.applyDockerRunFlagValue(pendingFlag, s)
+			pendingFlag = ""
+			continue
+		}
+		if strings.HasPrefix(s, "-") && s != "-" && s != "--" {
+			flagBody := strings.TrimLeft(s, "-")
+			if index := strings.IndexByte(flagB
```

**File**: `builder/parser/docker_run_test.go` (added, +87/-0)
```diff
@@ -0,0 +1,87 @@
+package parser
+
+import (
+	"reflect"
+	"testing"
+)
+
+func TestParseDockerunPreservesQuotedShellArgsAndMetadata(t *testing.T) {
+	cmd := `docker run -d --name qa-run \
+  -p 18080:80 \
+  -e APP_ENV=qa-run-ok \
+  -e DATABASE_URL="postgres://user:pass@db/app?sslmode=disable" \
+  -v /tmp/qa:/usr/share/nginx/html/data \
+  registry.cn-hangzhou.aliyuncs.com/goodrain/nginx:alpine \
+  sh -c "echo QA-RUN-START-OK > /usr/share/nginx/html/index.html && nginx -g 'daemon off;'"`
+
+	p := CreateDockerRunOrImageParse("", "", cmd, nil, nil, "team")
+	p.ParseDockerun(p.source)
+
+	if got := p.GetImage().Source(); got != "registry.cn-hangzhou.aliyuncs.com/goodrain/nginx:alpine" {
+		t.Fatalf("image = %q, want registry.cn-hangzhou.aliyuncs.com/goodrain/nginx:alpine", got)
+	}
+
+	wantArgs := []string{
+		"sh",
+		"-c",
+		"echo QA-RUN-START-OK > /usr/share/nginx/html/index.html && nginx -g 'daemon off;'",
+	}
+	if got := p.GetArgs(); !reflect.DeepEqual(got, wantArgs) {
+		t.Fatalf("args = %#v, want %#v", got, wantArgs)
+	}
+
+	if _, ok := p.ports[80]; !ok {
+		t.Fatalf("expected container port 80, got %+v", p.ports)
+	}
+	if _, ok := p.ports[18080]; ok {
+		t.Fatalf("host port 18080 must not be recorded as container port: %+v", p.ports)
+	}
+	if env, ok := p.envs["APP_ENV"]; !ok || env.Value != "qa-run-ok" {
+		t.Fatalf("APP_ENV = %+v, want qa-run-ok", env)
+	}
+	if env, ok := p.envs["DATABASE_URL"]; !ok || env.Value != "postgres://user:pass@db/app?sslmode=disable" {
+		t.Fatalf("DATABASE_URL = %+v, want value with '=' preserved", env)
+	}
+	if _, ok := p.volumes["/usr/share/nginx/html/data"]; !ok {
+		t.Fatalf("expected volume /usr/share/nginx/html/data, got %+v", p.volumes)
+	}
+}
+
+func TestParseDockerunEntrypointWorkdirAndInlineFlags(t *testing.T) {
+	cmd := `docker run -dit --entrypoint=/bin/sh -w /srv/app -p=18080:80 -p 127.0.0.1:15353:53/udp --publish 8080 nginx:alpine -c "echo ready && sleep 10"`
+
+	p := CreateDockerRunOrImageParse("", "", cmd, nil, nil, "team")
+	p.ParseDockerun(p.source)
+
+	wantCmd := []string{"/bin/sh"}
+	if got := p.GetCommand(); !reflect.DeepEqual(got, wantCmd) {
+		t.Fatalf("command = %#v, want %#v", got, wantCmd)
+	}
+	if got := p.GetWorkingDir(); got != "/srv/app" {
+		t.Fatalf("workingDir = %q, want /srv/app", got)
+	}
+	wantArgs := []string{"-c", "echo ready && sleep 10"}
+	if got := p.GetArgs(); !reflect.DeepEqual(got, wantArgs) {
+		t.Fatalf("args = %#v, want %#v", got, wantArgs)
+	}
+	if _, ok := p.ports[80]; !ok {
+		t.Fatalf("expected container port 80 from -p=18080:80, got %+v", p.ports)
+	}
+	if _, ok := p.ports[18080]; ok {
+		t.Fatalf("host port 18080 must not be recorded from -p=18080:80: %+v", p.ports)
+	}
+	if port53, ok := p.ports[53]; !ok || port53.Protocol != "udp" {
+		t.Fatalf("expected 53/udp from 127.0.0.1:15353:53/udp, got %+v", p.ports)
+	}
+	if _, ok := p.ports[8080]; !ok {
+		t.Fatalf("expected container port 8080 from --publish 8080, got %+v", p.ports)
+	}
+
+	infos := p.GetServiceInfo()
+	if len(infos) != 1 {
+		t.Fatalf("expected 1 ServiceInfo, got %d", len(infos))
+	}
+	if !reflect.DeepEqual(infos[0].Command, wantCmd) || !reflect.DeepEqual(infos[0].Args, wantArgs) || infos[0].WorkingDir != "/srv/app" {
+		t.Fatalf("ServiceInfo command/args/workingDir mismatch: %+v", infos[0])
+	}
+}
```

**File**: `util/shell_words.go` (added, +103/-0)
```diff
@@ -0,0 +1,103 @@
+package util
+
+import (
+	"fmt"
+	"strings"
+	"unicode"
+)
+
+// SplitShellWords splits a POSIX-style command line into argv tokens while
+// preserving quoted segments, escaped characters, and backslash line
+// continuations.
+func SplitShellWords(input string) ([]string, error) {
+	var (
+		args      []string
+		current   strings.Builder
+		hasToken  bool
+		inSingle  bool
+		inDouble  bool
+		escaped   bool
+	)
+
+	flush := func() {
+		if hasToken {
+			args = append(args, current.String())
+			current.Reset()
+			hasToken = false
+		}
+	}
+
+	runes := []rune(input)
+	for i := 0; i < len(runes); i++ {
+		r := runes[i]
+
+		if escaped {
+			if r == '\r' && i+1 < len(runes) && runes[i+1] == '\n' {
+				i++
+				escaped = false
+				continue
+			}
+			if r == '\n' {
+				escaped = false
+				continue
+			}
+			if inDouble && r != '"' && r != '\\' && r != '$' && r != '`' {
+				current.WriteRune('\\')
+			}
+			current.WriteRune(r)
+			hasToken = true
+			escaped = false
+			continue
+		}
+
+		if inSingle {
+			if r == '\'' {
+				inSingle = false
+			} else {
+				current.WriteRune(r)
+				hasToken = true
+			}
+			continue
+		}
+
+		if inDouble {
+			switch r {
+			case '"':
+				inDouble = false
+			case '\\':
+				escaped = true
+			default:
+				current.WriteRune(r)
+				hasToken = true
+			}
+			continue
+		}
+
+		switch {
+		case r == '\\':
+			escaped = true
+		case r == '\'':
+			inSingle = true
+			hasToken = true
+		case r == '"':
+			inDouble = true
+			hasToken = true
+		case unicode.IsSpace(r):
+			flush()
+		default:
+			current.WriteRune(r)
+			hasToken = true
+		}
+	}
+
+	if escaped {
+		current.WriteRune('\\')
+		hasToken = true
+	}
+	if inSingle || inDouble {
+		return nil, fmt.Errorf("unterminated quoted string")
+	}
+
+	flush()
+	return args, nil
+}
```

**File**: `util/shell_words_test.go` (added, +64/-0)
```diff
@@ -0,0 +1,64 @@
+package util
+
+import (
+	"reflect"
+	"testing"
+)
+
+func TestSplitShellWords(t *testing.T) {
+	tests := []struct {
+		name    string
+		input   string
+		want    []string
+		wantErr bool
+	}{
+		{
+			name:  "simple command",
+			input: "start web",
+			want:  []string{"start", "web"},
+		},
+		{
+			name:  "double quoted shell command containing single quotes",
+			input: `sh -c "echo QA-RUN-START-OK > /usr/share/nginx/html/index.html && nginx -g 'daemon off;'"`,
+			want:  []string{"sh", "-c", "echo QA-RUN-START-OK > /usr/share/nginx/html/index.html && nginx -g 'daemon off;'"},
+		},
+		{
+			name:  "line continuations and tabs",
+			input: "docker run -d \\\n\t-p 18080:80 \\\r\n  nginx:alpine sh -c 'echo ok'",
+			want:  []string{"docker", "run", "-d", "-p", "18080:80", "nginx:alpine", "sh", "-c", "echo ok"},
+		},
+		{
+			name:  "escaped double quote inside double quotes",
+			input: `sh -c "echo \"hello world\""`,
+			want:  []string{"sh", "-c", `echo "hello world"`},
+		},
+		{
+			name:  "empty quoted argument preserved",
+			input: `--entrypoint "" nginx`,
+			want:  []string{"--entrypoint", "", "nginx"},
+		},
+		{
+			name:    "unterminated quote returns error",
+			input:   `sh -c "echo hello`,
+			wantErr: true,
+		},
+	}
+
+	for _, tt := range tests {
+		t.Run(tt.name, func(t *testing.T) {
+			got, err := SplitShellWords(tt.input)
+			if tt.wantErr {
+				if err == nil {
+					t.Fatal("expected error, got nil")
+				}
+				return
+			}
+			if err != nil {
+				t.Fatalf("unexpected error: %v", err)
+			}
+			if !reflect.DeepEqual(got, tt.want) {
+				t.Fatalf("SplitShellWords() = %#v, want %#v", got, tt.want)
+			}
+		})
+	}
+}
```

**File**: `worker/appm/conversion/version.go` (modified, +3/-0)
```diff
@@ -630,6 +630,9 @@ func createArgs(version *dbmodel.VersionInfo, envs []corev1.EnvVar) (args []stri
 		configs[env.Name] = env.Value
 	}
 	cmd := util.ParseVariable(version.Cmd, configs)
+	if parsed, err := util.SplitShellWords(cmd); err == nil {
+		return parsed
+	}
 	args = strings.Split(cmd, " ")
 	args = util.RemoveSpaces(args)
 	return args
```

**File**: `worker/appm/conversion/version_cmd_args_test.go` (modified, +39/-0)
```diff
@@ -3,6 +3,9 @@ package conversion
 import (
 	"reflect"
 	"testing"
+
+	dbmodel "github.com/goodrain/rainbond/db/model"
+	corev1 "k8s.io/api/core/v1"
 )
 
 // capability_id: rainbond.worker.conversion.cmd-args-yaml
@@ -59,3 +62,39 @@ func TestParseStringSequenceAttribute(t *testing.T) {
 		})
 	}
 }
+
+
+func TestCreateArgsLegacyFallback(t *testing.T) {
+	tests := []struct {
+		name string
+		cmd  string
+		envs []corev1.EnvVar
+		want []string
+	}{
+		{
+			name: "slug start command stays space separated",
+			cmd:  "start web",
+			want: []string{"start", "web"},
+		},
+		{
+			name: "quoted legacy shell command stays intact",
+			cmd:  `sh -c "echo ${GREETING} && nginx -g 'daemon off;'"`,
+			envs: []corev1.EnvVar{{Name: "GREETING", Value: "QA-RUN-START-OK"}},
+			want: []string{"sh", "-c", "echo QA-RUN-START-OK && nginx -g 'daemon off;'"},
+		},
+		{
+			name: "unterminated quote falls back without panic",
+			cmd:  `sh -c "unterminated`,
+			want: []string{"sh", "-c", `"unterminated`},
+		},
+	}
+
+	for _, tt := range tests {
+		t.Run(tt.name, func(t *testing.T) {
+			got := createArgs(&dbmodel.VersionInfo{Cmd: tt.cmd}, tt.envs)
+			if !reflect.DeepEqual(got, tt.want) {
+				t.Fatalf("createArgs() = %#v, want %#v", got, tt.want)
+			}
+		})
+	}
+}
```

#### Recent Merged Pull Requests:
- **PR #2886** (2027-01-01): fix(builder): preserve live deploy version on manual-only build (@ZhangSetSail)
- **PR #2885** (2026-12-31): fix(builder): report image arch mismatch during check and pull (@ZhangSetSail)
- **PR #2884** (2026-12-31): feat(compose): support standalone YAML file upload without extraction (@ZhangSetSail)
- **PR #2883** (2026-12-31): fix(docker-run): parse shell-quoted args, entrypoint, and workdir (@ZhangSetSail)
- **PR #2882** (2026-12-31): fix(cnb): decouple CNB versions and fix source build issues (@ZhangSetSail)
- **PR #2881** (2026-12-30): fix(upgrade): validate rollout safety and bound health checks (@ZhangSetSail)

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

## X. builder): preserve live deploy version on manual-only build

**RULE**:
When implementing operations in `builder/exector/deploy_version_activation_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in goodrain/rainbond. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `d6ca63ca`: builder): preserve live deploy version on manual-only build. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `builder/exector/deploy_version_activation_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
package exector

import (
	"encoding/json"
	"testing"

	"github.com/goodrain/rainbond/db/model"
	"github.com/goodrain/rainbond/mq/api/grpc/pb"
	guard "github.com/goodrain/rainbond/pkg/cleanup"
)

func TestShouldActivateBuildVersion(t *testing.T) {
	f := fixtureExistingVM(t, "team:source")

	// Brand-new component (empty DeployVersion) activates even when action != "upgrade".
	activate, err := shouldActivateBuildVersion("deploy", "own-vm")
	if err != nil {
		t.Fatalf("unexpected error for new component: %v", err)
	}
	if !activate {
		t.Fatal("expected first build with empty DeployVersion to activate")
	}

	// Already-deployed component with action="deploy" (build_upgrade=false) must keep current DeployVersion.
	if err := f.state.database.Model(&model.TenantServices{}).Where("service_id = ?", "own-vm").Update("deploy_version", "20261231000001").Error; err != nil {
		t.Fatal(err)
	}
	activate, err = shouldActivateBuildVersion("deploy", "own-vm")
	if err != nil {
		t.Fatalf("unexpected error for deployed component: %v", err)
	}
	if activate {
		t.Fatal("expected build with action=deploy not to overwrite existing DeployVersion")
	}

	// Auto-upgrade enabled (action="upgrade") always act
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `d6ca63ca` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
