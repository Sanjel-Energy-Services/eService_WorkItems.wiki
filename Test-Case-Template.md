# Test Case Name: Update a Program

Identifier : PRG-UP-001

Version: eProgram 7.2.1 

Objective: Validate a program can be updated properly

## Context

* { links to the system collaboration diagram }

## Prerequisites

#### General conditions that must be met before starting test steps.

1. {instructions for setting up test}

2. {any tests that need to be run first}

   #### Focus: Broader requirements that need to be fulfilled before proceeding to 
   
   3. Blend Category list is updated

## Pre-conditions

#### Specific conditions that must be true or met before starting test steps

1. {any data preparation need to be set up, values are specified}

   #### **Focus**: Specific requirements directly related to the action or event that follows

   
   
   1. A program is imported. PRG2501424.00
      1. Import file attachment
   2. Blend Section data is imported properly.
   
   

## Direct URL(s)

1. {URLs that will be used in the test steps}

## Input data

1. {some sort of title}
    * {data}

## Instructions

<table>
<tr><th>Step No.</th><th>description</th><th>Value</th><th>Expected result</th><th>Actual Result</th><th>Test<br>Result</th></tr>
<tr><td>1.</td><td>{what a tester should do}</td><td>{Value used}</td><td>{what a tester should see when they do that}</td><td>{what a tester actually see}</td><td>{Pass/Fail}</td></tr>
</table>

| #     | Description                                                | Value | Expected Result                                              | Actual Result                                                | Test Result |
| ----- | ---------------------------------------------------------- | ----- | ------------------------------------------------------------ | ------------------------------------------------------------ | ----------- |
| 1     | Select the program and double click                        |       | The program is opened                                        |                                                              |             |
| 2     | Find Production Casing node and click on "Product Section" |       | Product section display with 1 Stage                         |                                                              |             |
| 2.1   | Click on the Event #1 blend                                |       | The record is highlighted                                    |                                                              |             |
| 2.2   | Click Edit button                                          |       | An editing panel is opened with the details of Event #1 blend |                                                              |             |
| 2.2.1 | Select "Preflush 1" in Category dropdownlist               |       | "Preflush 1" is selected                                     |                                                              |             |
| 2.3   | Click Update button                                        |       | Event #1 column Category value shows as "Preflush 1"         |                                                              |             |
| 3     | Click Finish button                                        |       | Success confirmation box pops up                             |                                                              |             |
| 3.1   |                                                            |       | Then blends event numbers maintain same and display in order | Modified Event # 1 record's Event Number is changed to 5, other records are resorted |             |
| 4     | Click OK button                                            |       | Return to program list window                                |                                                              |             |
|       |                                                            |       |                                                              |                                                              |             |



## Notes

* {any notes}



## History

| Iteration | Description                                            | Steps | Link to Task |
| --------- | ------------------------------------------------------ | ----- | ------------ |
| Oct 2025  | Fix update blend category caused event number resorted |       |              |
|           |                                                        |       |              |
|           |                                                        |       |              |



> 中文翻译

# 测试用例名称:

标识符 : { 按照公司命名规则创建唯一标识符 }

版本: { 版本, 链接 }

目标: { 测试的目的 }

## 环境

* { 系统协作图的链接 }

## 先决条件

#### 在开始测试步骤之前必须满足的通用条件。

1. { 设置测试的说明 }

2. { 需要首先运行的任何测试 }

    #### 重点: 在继续之前需要满足的更广泛的要求

## 预条件

#### 在开始测试步骤之前必须满足的具体条件

1. { 需要设置的数据准备, 值已指定 }

    #### **重点**: 与后续操作或事件直接相关的具体要求

## 直接URL(s)

1. { 测试步骤中将使用的URL }

## 输入数据

1. { 标题 }

    * { 数据 }

## 指令

<table>
<tr><th>步骤编号</th><th>描述</th><th>值</th><th>预期结果</th><th>实际结果</th><th>测试<br>结果</th></tr>
<tr><td>1.</td><td>{ 测试人员应执行的操作 }</td><td>{ 使用的值 }</td><td>{ 执行该操作时测试人员应看到的内容 }</td><td>{ 测试人员实际看到的内容 }</td><td>{ 通过/失败 }</td></tr>
</table>

## 备注

* { 任何备注 }

