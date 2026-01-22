<template>
  <page-layout :noTitle="true">
    <a-form-model class="home-search" layout="inline" :colon='false'>
      <a-form-model-item label="主机名">
        <a-input v-model.trim="hosts" placeholder="主机名" />
      </a-form-model-item>
      <a-form-model-item label="IP">
        <a-input v-model.trim="interfaces" placeholder="IP" />
      </a-form-model-item>
      <a-form-model-item label="采集状态">
        <a-select style="width: 80px" v-model.trim="available">
          <a-select-option :value="item.value" v-for="item in availableOption" :key="item.value">{{item.label}}</a-select-option>
        </a-select>
      </a-form-model-item>
      <a-form-model-item>
        <a-button type="primary" @click="init">查询</a-button>
        <a-button style="margin-left: 10px;" @click="resetData">重置</a-button>
        <a-button type="primary" style="margin-left: 10px;" @click="hostexport">导出</a-button>
      </a-form-model-item>
    </a-form-model>
    <div class="linux-list">
      <div class="table-wrapper">
        <a-table :loading="loading" :columns="columns" :data-source="list" @change="handleTableChange" :pagination="pagination" :rowKey="(record) => { return record.hostid;}">
        <span slot="hostid" slot-scope="record">{{record.hostid}}</span>
        <div slot="name" slot-scope="record">{{record.name}}</div>
        <div slot="interfaces" slot-scope="record">{{record.interfaces}}</div>
        <span slot="uptime" slot-scope="record">{{record.uptime||'--'}}</span>
        <div slot="cpu_utilization" slot-scope="text, record">
          <a-progress :percent="getPercent(text)" size="small" status="active" />
        </div>
        <div slot="memory_utilization" slot-scope="text, record">
          <a-progress :percent="getPercent(text)" size="small" status="active" />
        </div>
        <div slot="disk_utilization" slot-scope="text, record">
          <a-progress :percent="getPercent(text)" size="small" status="active" />
        </div>
        <div slot="ping" slot-scope="record">
          <a-tag v-if="record.ping.includes('Up')" color="#34af67">Up</a-tag>
          <a-tag v-else-if="record.ping.includes('Down')" color="#DC143C">Down</a-tag>
          <a-tag v-else status="default" color="#808080">Unknown</a-tag>
          {{record.ping_sec.replace(/\s/g, '') || '--'}}/{{record.ping_loss.replace(/\s/g, '') || '--'}}
        </div>
        <span slot="available" slot-scope="record">
          <a-tooltip>
            <template slot="title">
              {{record.error}}
            </template>
            <a-tag v-if="record.available == 1" color="#34af67">正常</a-tag>
            <a-tag v-else-if="record.available ==2" color="#DC143C">异常</a-tag>
            <a-tag v-else status="default" text="未知" />
          </a-tooltip>
        </span>
        <span slot="operation" slot-scope="record">
          <a-button class="pd20 paddingleft0" type="link" size="small" @click="seeGraph(record)">查看图形</a-button>
          <a-button class="pd20 paddingleft0" type="link" size="small" @click="seeDetail(record)">详细信息</a-button>
        </span>
      </a-table>
      </div>
      <a-modal :visible="visible" width="1400px" title="图形查看" @ok="handleCancel" @cancel="handleCancel">
        <a-row>
          <a-col>
            <a-form-model class="time-select" layout="inline" style=" display: flex; justify-content: center; align-items: center; width: 80%; height: 10%; margin: 0 auto;" :colon='false'>
              <a-form-model-item label="时间">
                <a-range-picker format="YYYY-MM-DD HH:mm:ss" :show-time="{ format: 'HH:mm', defaultValue:[moment('00:00:00', 'HH:mm:ss'),moment('23:59:59', 'HH:mm:ss')]}" v-model="timeValue"
                  @change="changeCreationTime" :getCalendarContainer="triggerNode=>{return triggerNode.parentNode || document.body}" />
              </a-form-model-item>
              <a-form-model-item>
                <a-button :style="{ marginRight: '10px' }" type="primary" @click="Query">查询</a-button>
                <a-button @click="restDate">重置</a-button>
              </a-form-model-item>
            </a-form-model>
          </a-col>
        </a-row>
        <a-row>
          <a-col>
            <div class="png-data-container">

              <div v-for="item in sortedPngData" :key="item.name" class="png-data-item">
                <h3 style="">{{ item.name }}</h3>
                <div class="png-container">
                  <img :src="`data:image/png;base64,${item.png}`" :alt="item.name" />
                </div>
              </div>
            </div>
          </a-col>
        </a-row>
      </a-modal>
    </div>
  </page-layout>
</template>

<script>
import PageLayout from '@/layouts/PageLayout'
import { hostList, hostExport, hostGraph } from '@/services/admin'
import moment from 'moment'
import { parseTimeFun } from '@/utils/formatter'
import echarts from 'echarts'
import FileSaver from 'file-saver'
import XLSX from 'xlsx'
require('echarts-liquidfill')
export default {
  name: 'LinuxList',
  components: {
    PageLayout
  },
  data() {
    return {
      moment,
      page: 1,
      pageSize: 10,
      hosts: '',
      ip: '',
      available: '',
      interfaces: '',
      hosttype: 'VM_LIN',
      loading: false,
      sortField: '',
      sortOrder: '',
      visible: false,
      timeValue: '',
      beginTime: '',
      endTime: '',
      availableOption: [
        { label: '正常', value: '1' },
        { label: '异常', value: '2' }
      ],
      columns: [
        {
          title: '主机ID',
          key: 'hostid',
          align: 'left',
          scopedSlots: { customRender: 'hostid' }
        },
        {
          title: '主机名',
          key: 'name',
          align: 'left',
          scopedSlots: { customRender: 'name' }
        },
        {
          title: 'IP地址',
          key: 'interfaces',
          align: 'left',
          scopedSlots: { customRender: 'interfaces' }
        },
        {
          title: '运行时长',
          key: 'uptime',
          align: 'left',
          scopedSlots: { customRender: 'uptime' }
        },
        {
          title: 'CPU使用率',
          key: 'cpu_utilization',
          dataIndex: 'cpu_utilization',
          align: 'left',
          width: '150px',
          sorter: true,
          scopedSlots: { customRender: 'cpu_utilization' }
        },
        {
          title: '内存使用率',
          key: 'memory_utilization',
          dataIndex: 'memory_utilization',
          align: 'left',
          width: '150px',
          sorter: true,
          scopedSlots: { customRender: 'memory_utilization' }
        },
        {
          title: '磁盘使用率',
          key: 'disk_utilization',
          dataIndex: 'disk_utilization',
          align: 'left',
          width: '150px',
          sorter: true,
          scopedSlots: { customRender: 'disk_utilization' }
        },
        {
          title: 'Ping(Sec/Loss)',
          key: 'ping',
          align: 'left',
          scopedSlots: { customRender: 'ping' }
        },
        {
          title: '采集状态',
          key: 'available',
          align: 'left',
          scopedSlots: { customRender: 'available' }
        },
        {
          title: '操作',
          key: 'operation',
          align: 'center',
          scopedSlots: { customRender: 'operation' }
        }
      ],
      list: [],
      pngData: [],
      sortedPngData: [],
      pagination: {
        total: 0,
        current: 1,
        'show-quick-jumper': true,
        'page-size-options': ['10', '20', '30', '40', '50', '100', '200'],
        pageSize: 10,
        'show-size-changer': true,
        'show-total': (total) => `共 ${total} 条数据`
      }
    }
  },
  created() {
    this.dates = new Date().getTime()
    let ntime = new Date(),
      qtime = new Date(new Date().getTime() - 2 * 60 * 60 * 1000)
    this.beginTime = parseTimeFun(qtime)
    this.endTime = parseTimeFun(ntime)
    this.timeValue = [
      moment(qtime, 'YYYY-MM-DD HH:mm:ss'),
      moment(ntime, 'YYYY-MM-DD HH:mm:ss')
    ]
    this.init()
  },
  methods: {
    init() {
      this.loading = true
      const params = {
        page: this.page,
        limit: this.pageSize,
        hosttype: this.hosttype,
        hosts: this.hosts,
        ip: this.interfaces,
        available: this.available
      }
      // 只有在有排序字段时才添加排序参数
      if (this.sortField && this.sortField !== '') {
        params.sortField = this.sortField
        params.sortOrder = this.sortOrder || 'asc'
      }
      hostList(params)
        .then((resp) => {
          let res = resp.data
          if (res.code == 200) {
            this.pagination.total = res.data.total
            this.pagination.current = this.page
            this.pagination.pageSize = this.pageSize
            this.list = res.data.items || []
            if (this.list.length > 0) {
              console.log('First item:', this.list[0])
              console.log('CPU:', this.list[0].cpu_utilization)
              console.log('Memory:', this.list[0].memory_utilization)
              console.log('Disk:', this.list[0].disk_utilization)
            }
          }
        })
        .finally(() => {
          this.loading = false
        })
    },
    changeCreationTime(e) {
      if (e.length) {
        this.beginTime = parseTimeFun(new Date(e[0]))
        this.endTime = parseTimeFun(new Date(e[1]))
      } else {
        this.beginTime = ''
        this.endTime = ''
      }
    },
    restDate() {
      let ntime = new Date(),
        qtime = new Date(new Date().getTime() - 2 * 60 * 60 * 1000)
      this.beginTime = parseTimeFun(qtime)
      this.endTime = parseTimeFun(ntime)
      this.timeValue = [
        moment(qtime, 'YYYY-MM-DD HH:mm:ss'),
        moment(ntime, 'YYYY-MM-DD HH:mm:ss')
      ]
    },
    handleTableChange(pagination, filters, sorter) {
      // ant-design-vue 表格 change 事件参数：pagination, filters, sorter
      // 切换页码
      this.page = pagination.current
      this.pageSize = pagination.pageSize
      // 处理排序
      if (sorter && (sorter.columnKey || sorter.field)) {
        const field = sorter.columnKey || sorter.field
        if (sorter.order) {
          // 有排序方向（升序或降序）
          this.sortField = field
          this.sortOrder = sorter.order === 'ascend' ? 'asc' : 'desc'
        } else {
          // 取消排序
          this.sortField = ''
          this.sortOrder = ''
        }
      } else {
        // 没有排序
        this.sortField = ''
        this.sortOrder = ''
      }
      this.init()
    },
    changePage(e) {
      // 兼容旧的分页方法（如果其他地方调用）
      this.page = e.current
      this.pageSize = e.pageSize
      this.init()
    },
    hostexport() {
      hostExport(
        {
          hosttype: this.hosttype,
          hosts: this.hosts,
          ip: this.interfaces,
          available: this.available
        },
        {
          responseType: 'arraybuffer'
        }
      ).then((resp) => {
        let filename = resp.headers['content-disposition']
          .split(';')
          .find((n) => n.includes('filename='))
          .replace('filename=', '')
          .trim()
        const url = window.URL.createObjectURL(new Blob([resp.data]))
        const link = document.createElement('a')
        link.href = url
        link.setAttribute('download', filename)
        document.body.appendChild(link)
        link.click()
      })
    },
    seeDetail(v) {
      this.$router.push('/host/lindetail?id=' + v.hostid + '&type=1')
    },
    seeGraph(v) {
      hostGraph(v.hostid, {
        start: this.beginTime,
        end: this.endTime
      }).then((resp) => {
        let res = resp.data
        if (res.code == 200) {
          this.hostid = v.hostid
          this.pngData = res.data.items
          this.sortPngData()
          this.visible = true
        }
      })
      // this.$router.push("/host/lindetail?id=" + v.hostid + "&type=2");
      // this.visible = true
    },
    Query() {
      hostGraph(this.hostid, {
        start: this.beginTime,
        end: this.endTime
      }).then((resp) => {
        let res = resp.data
        if (res.code == 200) {
          this.pngData = res.data.items
          this.sortPngData()
        }
      })
    },
    sortPngData() {
      this.sortedPngData = [...this.pngData].sort((a, b) => {
        return a.name.localeCompare(b.name)
      })
    },
    handleCancel() {
      this.visible = false
    },
    resetData() {
      if (this.hosts || this.interfaces || this.available) {
        this.hosts = ''
        this.interfaces = ''
        this.available = ''
        this.init()
      }
    },
    getPercent(value) {
      if (value === null || value === undefined || value === '') {
        return 0
      }
      // 去除百分号和空格，然后转换为数字
      const str = String(value).replace(/\s*%\s*/g, '').trim()
      const num = parseFloat(str)
      const result = isNaN(num) ? 0 : num
      return result
    },
    restDate() {
      let ntime = new Date(),
        qtime = new Date(new Date().getTime() - 2 * 60 * 60 * 1000)
      this.beginTime = parseTimeFun(qtime)
      this.endTime = parseTimeFun(ntime)
      this.timeValue = [
        moment(qtime, 'YYYY-MM-DD HH:mm:ss'),
        moment(ntime, 'YYYY-MM-DD HH:mm:ss')
      ]
    },
    changeCreationTime(e) {
      if (e.length) {
        this.beginTime = parseTimeFun(new Date(e[0]))
        this.endTime = parseTimeFun(new Date(e[1]))
      } else {
        this.beginTime = ''
        this.endTime = ''
      }
    }
  }
}
</script>

<style lang="less" scoped>
.card-avatar {
  width: 48px;
  height: 48px;
  border-radius: 48px;
}
.new-btn {
  border-radius: 2px;
  width: 100%;
  height: 187px;
}
.home-search {
  margin-bottom: 10px;
}
.time-select {
  margin-top: 10px;
  //水平居中

  display: flex;
}
.meta-content {
  position: relative;
  overflow: hidden;
  text-overflow: ellipsis;
  display: -webkit-box;
  height: 64px;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
}
.linux-list {
  /deep/ .ant-progress-bg {
    height: 14px !important;
  }
  /deep/ .ant-progress-text {
    margin-left: 2px;
  }
  .table-wrapper {
    overflow-x: auto;
    -webkit-overflow-scrolling: touch;
    width: 100%;
    min-width: 0;
    /deep/ .ant-table {
      min-width: 1200px;
    }
  }
}
.png-data-container {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
}

.png-data-item {
  text-align: center;
  margin: 20px;
}

.png-container {
  display: flex;
  justify-content: center;
}
</style>
